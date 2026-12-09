---
{"title":"EIP-712 Typed structured data hashing and signing","date":"2026-12-10","category":"writing","tags":[],"summary":"","section":["EIP 기술 블로그 작성"]}
---

# EIP - 712

EIP - 712는 이더리움에서 사람이 읽을 수 있는 형태로 구조화된 데이터에 서명하기 위한 표준이다. 한 마디로, 지갑에서 서명 요청이 떴을 때, 의미를 알 수 없는 16진수 덩어리 대신 "무엇에 서명하는지"를 알아볼 수 있게 해주는 규격이다.

# 왜 필요한가?

기존의 `eth-sign`은 임의의 32바이트 해시에 서명한다.

````EIP-712
From:     Cow (0xCD2a...)
To:       Bob (0xbBbB...)
Contents: Hello, Bob!****
````

또한 스마트 컨트랙트도 이 서명을 같은 규칙으로 검증할 수 있다.

# 서명 대상의 전체 구조

실제로 서명하는 값은 아래 바이트를 이어 붙인 뒤 keccak256으로 해시한 값이다.

`keccak256( "\x19\x01" ‖ domainSeparator ‖ hashStruct(message) )`

- \x16 : EIP-191 접두사. 이 데이터가 실제 트랙잭션(RLP)으로 해석되지 않게 막음
- \x01 : EIP-191의 버전 바이트. 0x01이 EIP-712 구조화 데이터를 뜻함
- domainSeparator : 어느 앱, 어느 체인, 어느 컨트랙트에서 쓰는 서명인지 나타냄
- hashStruct(message) : 실제 메시지 내용의 해시

# 도메인 구분자 (Domain Separator)

`EIP712Domain`이라는 특별한 구조체를 해시한 값이다.

````solidity
struct EIP712Domain {
    string  name;              // 앱 이름 (예: "Uniswap")
    string  version;           // 버전 (예: "1")
    uint256 chainId;           // 체인 ID (메인넷 = 1)
    address verifyingContract; // 서명을 검증할 컨트랙트 주소
    bytes32 salt;              // 추가 구분값 (선택)
}
````

모든 필드는 선택 사항이고, 필요한 것만 넣으면 된다.

이 값의 역할은 리플레이 공격 방지이다. A 앱에서 만든 서명은 B앱이나 다른 체인에서 재사용할 수 없다.

# hashStruct : 구조체를 해시하는 방법

```
hashStruct(s) = keccak256( typeHash ‖ encodeData(s) )
typeHash      = keccak256( encodeType(s의 타입) )
```

encodeType : 타입 정의를 문자열로 표현

````solidity
struct Person { string name; address wallet; }
struct Mail   { Person from; Person to; string contents; }
````

위 구조체에서 `Mail`의 타입 문자열은 다음과 같다.

`Mail(Person from, Person to, string contents)Person(string name, address wallet)`

규칙은 2가지이다.

- 공백 없이 타입 이름 형식으로 쓴다.
- 참조하는 하위 구조체는 뒤에 이름순으로 정렬해서 붙힌다.

encodeData : 각 필드를 32바이트로 인코딩

# 지갑 RPC : `eth_signTypedData_v4`

dApp은 지갑에 이런 JSON을 넘긴다.

````json
{
  "types": {
    "EIP712Domain": [
      { "name": "name", "type": "string" },
      { "name": "version", "type": "string" },
      { "name": "chainId", "type": "uint256" },
      { "name": "verifyingContract", "type": "address" }
    ],
    "Person": [
      { "name": "name", "type": "string" },
      { "name": "wallet", "type": "address" }
    ],
    "Mail": [
      { "name": "from", "type": "Person" },
      { "name": "to", "type": "Person" },
      { "name": "contents", "type": "string" }
    ]
  },
  "primaryType": "Mail",
  "domain": { "name": "Ether Mail", "version": "1", "chainId": 1, "verifyingContract": "0xCcCC..." },
  "message": {
    "from": { "name": "Cow", "wallet": "0xCD2a..." },
    "to":   { "name": "Bob", "wallet": "0xbBbB..." },
    "contents": "Hello, Bob!"
  }
}
````

Ethernaut 문제 풀이 때  쓰는 "MetaMask" 같은 지갑에서 실제로 쓰는 메서드는 v4이다. 이버전이 배열과 중첩 구조체를 지원한다.

# 컨트랙트에서 검증하기

````solidity
bytes32 digest = keccak256(abi.encodePacked(
    "\x19\x01",
    DOMAIN_SEPARATOR,
    keccak256(abi.encode(MAIL_TYPEHASH, hashPerson(mail.from), hashPerson(mail.to), keccak256(bytes(mail.contents))))
));
address signer = ecrecover(digest, v, r, s);
require(signer == mail.from.wallet, "invalid signature");
````

실무에서는 OpenZeppelin의 `EIP712`와 `ECDSA` 라이브러리를 많이 쓴다.
이걸 쓰면 도메인 처리를 직접 구현할 필요가 거의 없다.

# 주요 활용 사례

- EIP-2612 permit : apporve 트랙잭션 없이 서명만으로 토큰 사용을 승인한다. -> 가스비 X
- Uniswap Permit2 : 여러 토큰의 승일을 서명으로 관리한다.
- OpenSea Seaport, DEX 오프체인 주문서 : 주문얼 서명으로 만들고 체결할 때만 온체인에 올린다.
- 메타 트랜잭션과 가스리스 투표 : Snapshot이나 Compunt 거버넌스의 서명 투표 등이 있다.
- Safe 멀티 시그 : 서명자들이 트랜잭션에 EIP-712로 서명한다.

# 한 줄 요약?

EIP-712는 서명 데이터와 타입 구조와 도메인 정보를 붙이는 표준이다. 덕분에 사용자는 무엇에 서명하는지 읽을 수 있고, 컨트랙트는 그 서명을 안전하게 검증할 수 있다.
