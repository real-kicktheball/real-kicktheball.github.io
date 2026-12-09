---
{"title":"EIP-1559 Fee market change","date":"2026-12-10","category":"writing","tags":[],"summary":"","section":["EIP 기술 블로그 작성"]}
---

# 왜 필요한가

EIP-1559 이전에는 수수료가 최고가 경매(first-price auction) 방식으로 정해졌다.

- 사용자가 `gasPrice`를 직접 정했고, 채굴자는 높게 부른 트랜잭션부터 블록에 넣었다.
- 적정 가격을 알 수 없어서 과다 지불이 흔했다. 반대로 너무 낮게 부르면 트랜잭션이 몇 시간씩 처리되지 않았다.
- 블록 크기가 고정돼 있어서 수요가 잠깐만 몰려도 수수료가 폭등
- 수수료가 전부 채굴자에게 갔다. 그래서 채굴자가 수수료를 조작하거나 오프체인에서 따로 거래할 유인이 있었다.

# 핵심 아이디어

수수료를 두 부분으로 나눈다.

`총 수수료 = (기본 수수료 base fee + 우선순위 수수료 priority fee) x 사용한 가스`

| 구분           | 정하는 주체        | 받는 곳             |
| ------------ | ------------- | ---------------- |
| Base fee     | 프로토콜이 자동으로 계산 | 소각 : 아무도 받지 않음   |
| Priority fee | 사용자           | 블록 생성자 (지금은 검증자) |

# Base fee는 어떻게 정해지나

탄력적인 블록 크기

- 블록마다 목표 가스량(target)이 있고, 이는 가스 한도(gas limit)의 절반이다.
- 블록은 목표의 최대 2배까지 채울 수 있다. 이 2를 `ELASTICITY_MULTIPLIER`라고 부른다.
- 도입 당시 기준으로 목표 1,500만, 최대 3,000만 가스였다.

블록마다 조정

`다음 base fee = 현재 base fee x (1 + 사용 가스 - 목표) / 목표 / 8`

- 블록이 목표보다 많이 차면 base fee가 오르고, 덜 차면 내려간다.
- 한 블록에서 바뀔 수 있는 폭은 최대 +-12.5%이다. `BASE_FEE_MAX+CHANGE+DEMONIATOR = 8`이 이 한도를 정한다.

| 직전 블록 상태        | base fee 변화 |
| --------------- | ----------- |
| 가득 참 (목표의 200%) | + 12.5%     |
| 목표만큼 참 (100%)   | 그대로         |
| 비어 있음 (0%)      | - 12.5%     |

이렇게 하면 수수료가 급격하게 튀지 않고 부드럽게 움직인다. 지갑도 다음 블록의 base fee를 거의 정확하게 예측할 수 있다. 런던 포크 첫 블록의 시작값은 1gwei이다.

# 새 트랙잭션 형식 : Type 2

EIP-1559는 EIP-2718의 타입 트랙잭션 구조를 써서 `0x02` 타입을 새로 정의한다.

````
0x02 || rlp([chain_id, nonce, max_priority_fee_per_gas, max_fee_per_gas,
             gas_limit, destination, amount, data, access_list,
             signature_y_parity, signature_r, signature_s])
````

기존의 `gasPrice` 하나가 두 필드로 바뀌었다.

- `maxFeePerGas` : 가스 1단위당 최대로 낼 수 있는 총액(base fee + tip)
- `maxPriorityFeePerGas` : 블록 생성자에게 줄 팁의 최대치

실제로 내는 금액

````
priority fee   = min(maxPriorityFeePerGas, maxFeePerGas − baseFee)
실제 가스 가격 = baseFee + priority fee
환불           = (maxFeePerGas − 실제 가스 가격) × 사용한 가스
````

`maxFeePerGas`가 base fee보다 낮으면 그 트랜잭션은 해당 블록에 들어갈 수 없다.

(계산 예시)
조건이 다음과 같다고 가정!

- base fee = 20 gwei
- maxFeePerGas = 50 gwei
- maxPriorityFeePerGas = 2 gwei
- 사용 가스 = 21,000

계산하면 이렇다.

- 실제 가스 가격은 20 + 2 = 22 gwei
- 20 x 21,000 = 420,000 gwei가 소각된다.
- 2 x 21,000 = 42,000 gwei는 검증자가 받는다.

`maxFee`를 넉넉하게 잡아도 쓰지 않은 부분은 돌려받기 때문에 과다 지불 걱정이 크게 줄었다.

# 한계와 주의할 점

- 수수료 자체가 싸지는 건 아니다. 수수료를 예측하기 쉽고 덜 낭비되게 만든거지, 수요가 많으면 base fee는 계속 오른다. 수수려를 낮추는 건 롤업이나 EIP-4844 같은 확장성 해법이 맡는다.
- 블록이 최대 2배까지 커질 수 있어서 노드가 순간적으로 처리해야 할 부하가 커진다.
- 수요가 갑자기 몰리면 base fee가 따라 오르는 동안 몇 블록이 걸린다.
