---
{"title":"ERC-20 Token Standard","date":"2026-12-10","category":"writing","tags":[],"summary":"","section":["EIP 기술 블로그 작성"]}
---

## 들어가기 : 토큰이 100개면 지갑도 100개여야 할까?

메타마스크를 열면 USDC, DAI, UNI, SHIB... 수백 종의 토큰 잔액이 똑같은 UI로 보인다. 거래소에 토큰을 입금할 때도, 유니스왑에서 스왑할 때도 토큰마다 다른 절차를 밟지 않는다.

그런데 이 토큰들을 전부 서로 다른 팀이, 서로 다른 시기에, 서로 다른 코드로 만든 별개의 스마트 컨트랙트이다. 지갑 개발자가 토큰 하나하나의 코드를 들여다보고 대응했다면 이 생태계는 성립할 수 없다.

이걸 가능하게 마든 것이 `ERC-20`, 공식 명칭 `EIP-20`이다. 
지금은 이더리움에서 `토큰`이라는 말과 같다.

| 이 글의 핵심 질문 : 지갑과 거래소는 서로 다른 토큰을 어떻게 `같은 방식`으로 다룰까?

## ERC-20의 등장 : 약속이 없던 시절

`ERC-20` 이전에도 이더리움 위에 토큰을 만들 수 있었다. 문제는 만드는 방법이 제각각이였다는 것이다.

- A 토큰의 잔액 조회 함수 이름은 `getBalance`
- B 토큰의 잔액 조회 함수 이름은 `Balance`
- C 토큰의 전송 함수는 `send`, D 토큰의 전송 함수는 `sendToken`

지갑이 이 모든 토큰을 지원하려면 토큰마다 개별 코드를 짜야한다. 토큰이 새로 나올 때마다 거래소, 지갑이 일일이 대응해야 하니, 토큰 발행자 입장에서도 `에더서도 지원 안되는 토큰`이 되기 쉬웠다.

`ERC-20`의 아이디어는 간단하다.

| "토큰이라면 최소한 이 함수들을 이 이름, 이 형태로 제공하라"

즉, `ERC-20`은 새로운 기술이 아니라 `공통 인터페이스`이다.
토큰이 이 약속만 지키면, 지갑과 거래손느 토큰의 내부구현을 몰라도 `balanceOf`, `transfer` 같은 정해진 이름의 함수를 호출하는 것만으로 모든 토큰을 동일하게 다룰수 있다. 이것이 공식 문서가 말하는 동기(Motivation)이다. - "표준 인터페이스는 토큰이 지갑부터 탈중앙화 거래소까지 다른 애플리케이션에서 재사용될 수 있게 한다."

## 핵심 통찰 : 토큰은 "코인"이 아니라 "장부 한 줄"

가장 먼저 깨야 할 오해가 있다. `ERC-20` 토큰은 지갑 안에 들어있는 물건이 아니다. 토큰 컨트랙트 내부에는 본질적으로 같은 잔액 장부 하나가 있을 뿐이다.

````solidity
mapping(address -> uint256) balances;
// 0xBLACK -> 1500
// 0xNUT -> 20
````

"내가 USDC 1,500개를 가지고 있다."는 말은, USDC 컨트랙트의 장부에 내 주소가 1,500으로 적혀 있다는 뜻이다. 내 지갑에는 아무것도 없다. 지갑은 그저 이 장부를 조회해서 보여주는 창일 뿐이다.

- 전송 : 장부에서 내 숫자를 줄이고 상대 숫자를 늘리는 것
- 잔액 : 장부에서 내 주소에 적힌 숫자를 읽는 것

이 관점을 잡고 나면 `ERC-20`의 함수들이 왜 이렇게 생겼는지 자연스럽게 이해된다.

## 인터페이스 뜯어보기

`ERC-20`이 요구하는 함수는 크게 조회, 전송, 위임(승인) 세 그룹이다.

### 조회 - 장부 읽기

````solidity
function totalSupply() public view returns (uint256)
function balanceOf(address _owner) public view returns (uint256 balance)
````

- `totalSupply` : 이 토큰이 세상에 총 몇 개 발행됐는가
- `balanceOf` : 그 주소가 몇 개 가지고 있는가? <- 지갑이 잔액을 표시할 때 호출하는 바로 그 함수

여기에 선택 사항인 메타데이터는 3종이 있다.

````solidity
function name()     public view returns (string)   // "USD Coin"
function symbol()   public view returns (string)   // "USDC"
function decimals() public view returns (uint8)    // 6
````

`decimals`는 특히 중요한데, 이더리움은 소수점을 모른다. 블록체인에 저장되는 잔액은 항상 정수이다.
`decimals`가 6이면 장부에 적힌 1500000을 사람이 보는 화면에서 1.5로 나눠 보여주라는 뜻이다.

### 전송 - 내가 직접 보내기

````solidity
function transfer(address _to, uint256 _value) public returns (bool success)
````

내 잔액에서 to에게 value만큼 보낸다. 잔액이 부족하면 거래가 실패한다. 그리고 성공하면 반드시 Transger 이벤트를 발생시켜야 한다.

### 위임 - 대신 보낼 권한을 주기 

여기가 `ERC-20`에서 가장 헷갈리면서 중요한 부분이다.

````solidity
function approve(address _spender, uint256 _value) public returns (bool success)
function transferFrom(address _from, address _to, uint256 _value) public returns (bool success)
function allowance(address _owner, address _spender) public view returns (uint256 remaining)
````

왜 이게 필요할까? 유니스왑에서 USDC를 스왑하는 상황을 생각하면 스왑을 시행하려면 유니스왑 컨트랙트가 내 지갑에서 USDC를 가져가야 한다. 그런데 내 토큰을 남이 마음대로 가져가게 둘 수는 없다.

그래서 ERC-20은 2단계 모델을 쓴다.

1. 승인 : 내가 USDC 컨트랙트에 "유니스왑 컨트랙트가 내 돈을 최대 100까지 가져가도 돼"라고 등록한다 -> 장부와 별도로 허용량 장부에 기록된다.
2. 대리 전송  : 이제 유니스왑 컨트랙트가 transferFrom(나, 풀, 100)을 호출하면, 컨트랙트는 "이 사람이 100까지 허락했나?"를 `allowance`에서 확인한 뒤 전송을 실행한다.

이 `approve` -> `transgerFrom` 패턴이 DeFi 전체가 돌아가는 바탕이다. 디앱을 쓸 때 "Approve" 버튼을 먼저 누른 뒤에야 실제 거래가 되는 이유가 바로 이것이다.

### Transfer 로그 : 지갑과 거래소가 실제로 들여다보는 곳

ERC-20에는 함수뿐 아니라 이벤트 두 개가 명세돼 있습니다.

````solidity
event Transfer(address indexed _from, address indexed _to, uint256 _value)
event Approval(address indexed _owner, address indexed _spender, uint256 _value)
````

`transfer/transferFrom`이 성공하면 반드시 `Transfer` 이벤트를 발생시켜야 한다. 이 이벤트는 블록체인에 로그로 영구 기록된다.

거래소와 지갑, 블록 익스플로러는 이 로그를 보고 잔액 변화를 추적하기 때문에 중요하다.

- 거래소는 모든 블록의 `Transfer`로그 중 `to`가 "내 입금 주소"인 것을 감시하닥, 발견하면 "입금 완료"처리를 한다.
- 이더스캔의 토큰 전송 내역(ERC-20 Transfer 탭)은 전부 이 `Transfer`로그를 모아 보여주는 것이다.
- `indexed` 키워드가 붙은 `from`, `to`는 필터링용 색인이 되어, "특정 주소가 관련된 전송만 뽑아 오기"를 빠르게 할 수 있게 한다.

즉, 함수 호출(balanceOf)이 "지금 이 순간의 잔액"을 알려준다면, `Tranfer`로그는 "잔액이 어떻게 변해 왔는가"의 역사를 제공한다. 둘을 합쳐야 지갑/거래소가 토큰을 제대로 다룰 수 있다.

### 마무리

ERC-20의 본질은 화려한 기술이 아니라 "토큰이라면 이 함수들을 이 모양으로 제공하라"는 사회적 약속이다. 마치 프로토콜 

이 약속 덕분에,

- 토큰은 잔액 장부 한 줄로 환원
- 지갑, 거래소는 내부 구현을 몰라도 balanceOf, transfer로 누구나 똑같이 다룸
- Transfer 로그를 통해 잔액 변화의 역사가 투명하게 추적됨

"서로 다른 토큰을 어떻게 같은 방식으로 다루는가"에 대한 답은 결국 ERC-20이였다.
토큰들이 서로 다르지 않기로 약속했기 때문.
