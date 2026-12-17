---
{"title":"35. Elliptic Token","date":"2026-12-11","category":"ctf","section":["ethernaut 문제 올클리어"],"tags":["Ethernaut","Web3","Solidity"],"summary":"Ethernaut Elliptic Token 풀이."}
---

# 35. Elliptic Token

````challenge
BOB created and owns a new ERC20 token with an elliptic curve–based signed voucher redemption system called EllipticToken ($ETK). Bob can create vouchers off-chain that can be redeemed on-chain for $ETK. The contract also includes a permit system based on elliptic curve signatures.

Bob is a lazy developer and “optimized” some steps of the ECDSA algorithm. Can you find the flaw?

Your goal is to steal the $ETK tokens that ALICE (`0xA11CE84AcB91Ac59B0A4E2945C9157eF3Ab17D4e`) just redeemed.

  Things that might help:

- Look for any missing step in the [Elliptic Curve Digital Signature Algorithm (ECDSA)](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm).

Good luck. Elliptic curves do not forgive domain confusion.
````

````solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.28;

import {Ownable} from "openzeppelin-contracts-08/access/Ownable.sol";
import {ECDSA} from "openzeppelin-contracts-08/utils/cryptography/ECDSA.sol";
import {ERC20} from "openzeppelin-contracts-08/token/ERC20/ERC20.sol";

contract EllipticToken is Ownable, ERC20 {
    error HashAlreadyUsed();
    error InvalidOwner();
    error InvalidReceiver();
    error InvalidSpender();

    constructor() ERC20("EllipticToken", "ETK") {}

    mapping(bytes32 => bool) public usedHashes;

    function redeemVoucher(
        uint256 amount,
        address receiver,
        bytes32 salt,
        bytes memory ownerSignature,
        bytes memory receiverSignature
    ) external {
        bytes32 voucherHash = keccak256(abi.encodePacked(amount, receiver, salt));
        require(!usedHashes[voucherHash], HashAlreadyUsed());

        // Verify that the owner emitted the voucher
        require(ECDSA.recover(voucherHash, ownerSignature) == owner(), InvalidOwner());

        // Verify that the receiver accepted the voucher
        require(ECDSA.recover(voucherHash, receiverSignature) == receiver, InvalidReceiver());

        // Nullify the voucher
        usedHashes[voucherHash] = true;

        // Mint the tokens
        _mint(receiver, amount);
    }

    function permit(uint256 amount, address spender, bytes memory tokenOwnerSignature, bytes memory spenderSignature)
        external
    {
        bytes32 permitHash = keccak256(abi.encode(amount));
        require(!usedHashes[permitHash], HashAlreadyUsed());
        require(!usedHashes[bytes32(amount)], HashAlreadyUsed());

        // Recover the token owner that emitted the permit
        address tokenOwner = ECDSA.recover(bytes32(amount), tokenOwnerSignature);

        // Verify that the spender accepted the permit
        bytes32 permitAcceptHash = keccak256(abi.encodePacked(tokenOwner, spender, amount));
        require(ECDSA.recover(permitAcceptHash, spenderSignature) == spender, InvalidSpender());

        // Nullify the permit
        usedHashes[permitHash] = true;

        // Approve the spender
        _approve(tokenOwner, spender, amount);
    }
}
````

## 빠진 단계 : "메시지 해싱"

ECDSA 서명은 원래 이렇게 만들어진다.

1. 메시지 m을 해시해서 z = hash(m)을 만든다
2. z에 서명한다.

`permit`은 1단계를 건너뛴다.

````solidity
address tokenOwner = ECDSA.recover(bytes32(amount), tokenOwnerSignature);
````

`amount`라는 공격자가 마음대로 정하는 숫자를 해시도 거치지 않고 그대로 z로 쓴다. 해싱 단계가 없으면 이런 일이 가능해진다.

| 누군가의 공개키만 알면, 개인키 없이도 어떤 z에 대해서는 유효한 서명 `(r, s)`를 만들 수 있다.

방법은 밑과 같다. 임의의 수 `a, b`를 고른다.

````
R = a·G + b·Q        (Q = 앨리스의 공개키)
r = R.x
s = r · b⁻¹
z = a · r · b⁻¹      (mod n)
````

이렇게 만든 `(r, s)`는 z에 대한 앨리스의 서명으로 검증을 통과한다. z를 우리가 고를 수는 없고 계산 결과로 정해지지만, `permit`은 `amount = z`를 그대로 받아 주니까 문제가 없다. 원래는 `z = hash(m)`이라서 m을 역산할 수 없으니 이게 무의미한데, 해시를 빼 버려서 공격이 성립한다.

## 앨리스의 공개키는 어디서?

앨리스는 `redeemVoucher` 때 `voucherHash`에 서명했다. 서명과 해시가 있으면 공개키를 복원할 수 있다. (`ecrecover`가 하는 일이 바로 이거다.). 그 서명은 인스턴스 생성 트랜잭션 안에 체인에 공개돼 있다.

그 서명을 `permit`에 그대로 재사용할 수는 없다. `usedHashes`검사가 그걸 막으려고 있는거다. 그래서 공개키만 뽑아서 새 서명을 위조하는거다.

## 전체 흐름

1. 앨리스의 서명 -> 공개키 복원
2. 공개키로 `(amount = z, r, s)` 위조
3. spender 서명 : `keccak(alive, spender, amount)`에 대한 해시 원본 서명이 필요한데, MetaMask는 이런 서명을 못 해준다. 그래서 일회용 지갑을 새로 만들어서 그 키로 서명한다.
4. `permit(amount, spender, 위조서명, spender서명)` -> 앨리스가 spender에게 approve한 상태가 된다.
5. spender가 `transFrom(alice, player, 앨리스 잔액)` -> 탈취 완료

````console
player 계정(0x7342…f832)으로 실행:

await sendTransaction({from: player, to: contract.address, data: "0xdffd3ac8c7a576d54bb305ee073cbf10e4e8581a555e03c8caa60246a3e7d0a18bff0ea0000000000000000000000000d9b43fc23b4e9c9c5cca0bcab8bef8848f0d7d5f000000000000000000000000000000000000000000000000000000000000008000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000000041eec8f834021e837eaa97cc1aa866ae1a3767175ee2a0364d9a6cf34aed4ab1561d9e202d9355c09e6dd6b3f02c29225bbabef1d473f3f632ef05df66be6915b51b00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000004177cf7c7f2414a672ea9a93651e761fec841b13d75b04a5ee32b9d9abf6c2095300f4640d339aa9071edc626505285df6659742807b33099968b3fc0c46864adc1c00000000000000000000000000000000000000000000000000000000000000"});
await sendTransaction({from: player, to: "0xd9b43fc23b4e9c9c5cca0bcab8bef8848f0d7d5f", value: toWei("0.002")});

spender 계정(0xd9b4…7d5f)으로 바꾼 다음:

await sendTransaction({from: "0xd9b43fc23b4e9c9c5cca0bcab8bef8848f0d7d5f", to: "0x7A90767FB4e1d81b14945E60f59334f680b28871", data: "0x23b872dd000000000000000000000000a11ce84acb91ac59b0a4e2945c9157ef3ab17d4e0000000000000000000000007342ad269865bd42e594b55ba3296692e2e4f8320000000000000000000000000000000000000000000000008ac7230489e80000"});

다시 player 계정으로 돌아와서:

(await contract.balanceOf("0xA11CE84AcB91Ac59B0A4E2945C9157eF3Ab17D4e")).toString()
````

서명 계산식

````
기호
- G: secp256k1 생성점, n: 곡선 차수
- Q: 앨리스 공개키, z: 서명 대상 값

1. 앨리스 공개키 복원

팩토리 코드에 상수로 들어 있던 앨리스 서명 (r, s, v)와 바우처 해시로 계산해요.

z0 = keccak256(abi.encodePacked(amount, ALICE, salt))
     amount = 10e18
     salt   = 0x04a078de06d9d2ebd86ab2ae9c2b872b26e345d33f988d6d5d875f94e9c8ee1e

R  = (r, y)        ← v로 y의 홀짝을 결정 (v=27 짝수, 28 홀수)
Q  = r⁻¹ · (s·R − z0·G)   (mod n)

2. 개인키 없이 서명 위조

R' = a·G + b·Q
r' = R'.x
s' = r' · b⁻¹          (mod n)
z' = a · s'  = a · r' · b⁻¹   (mod n)
v' = 27 + (R'.y 홀짝)

검증해 보면:

r'⁻¹ · (s'·R' − z'·G)
= r'⁻¹ · (s'·a·G + s'·b·Q − a·s'·G)
= r'⁻¹ · (s'·b) · Q
= r'⁻¹ · r' · Q
= Q

3. spender 서명

h = keccak256(abi.encodePacked(ALICE, spender, amount))
k = 랜덤
(x, y) = k·G
r = x,  s = k⁻¹ · (h + r·d)   (mod n)

위조 핵심 코드 (Python)

a = randbelow(N); b = randbelow(N)
R = add(mul(a, G), mul(b, Q))
r = R[0]
s = r * pow(b, -1, N) % N
z = a * s % N
v = 27 + (R[1] & 1)
if s > N // 2:
    s = N - s
    v = 55 - v
assert recover(z, r, s, v) == Q
````
![스크린샷 2026-12-17 160931](/assets/uploads/mxr7zisd.png)

후... 제일 어려운 문제 이걸로 갱신;;
