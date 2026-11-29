---
{"title":"LAST RECEIPT","date":"2026-11-28","category":"ctf","section":["나이츠 프론티어에서 팀을 모아 온라인 CTF 참여하기"],"tags":["N0v4CTF 2026","나이츠 프론티어","reverse"],"summary":"N0v4 CTF 2026 reverse 문제 풀이."}
---

# LAST RECEIPT

[대회 후기](/posts/2026-11-29-knights-frontier-online-ctf.html)

## 요약

키오스크 프로그램은 24글자 티켓을 순서를 섞어 검사한다. 실행 파일의 검사 표를 읽고 각 연산을 거꾸로 적용하면, 실제로 승인되는 티켓을 복원할 수 있다.

## 풀이 원리

첨부 ZIP의 `last_receipt`는 64비트 리눅스 실행 파일이다. 입력은 한 줄이며, 프로그램은 정확히 24개의 출력 가능한 ASCII 문자(`!`부터 `~`까지)를 요구한다. `strings`에는 `NVR{strings_are_not_receipts}`, `NVR{receipt_chain_valid}`, `NVR{refund_approved}`가 보이지만 이 문자열을 입력하면 모두 `Ticket rejected.`가 나온다. 따라서 문자열 목록만으로 답을 고를 수 없다.

`objdump -d -M intel last_receipt`로 보면 다음 주소들이 핵심이다. 주소는 실행 파일 안의 상대 주소다.

| 위치 | 관찰한 검사 |
| --- | --- |
| `0x13f2–0x1418` | 입력 길이가 24인지, 각 바이트가 `0x21–0x7e`인지 확인 |
| `0x12b9–0x12e3` | 표에서 다음 항목 번호, 덧셈값, 목표값, 검사 바이트를 읽음. 검사 바이트가 `다음 번호 XOR 덧셈값 XOR 목표값 XOR 0x5a`인지 확인 |
| `0x12e9–0x1345` | 입력의 `(3 + 5×단계) % 24`번째 글자를 변환하여 목표값과 비교 |
| `0x1354–0x136e` | 24단계가 모두 맞고 마지막 다음 번호가 `0xff`인지 확인 |

`XOR`는 같은 값으로 다시 적용하고, `rol8`은 `ror8`로 되돌린다.

한 단계의 실제 검사는 다음 식으로 정리된다. `key`와 `salt`는 단계마다 바뀌는 값이다. `add`와 `target`은 표의 해당 항목에 저장된 값이다.

```text
rol8(((입력글자 XOR key) + add) mod 256, 단계 mod 7 + 1)
    XOR target XOR salt == 0
```

첫 단계는 표의 14번 항목(파일 오프셋 `0x2103`)을 읽는다. 네 바이트는 `08 e2 56 e6`이며, 각각 다음 번호 `8`, 덧셈값 `0xe2`, 목표값 `0x56`, 검사 바이트 `0xe6`이다. 실제로 `0x08 ^ 0xe2 ^ 0x56 ^ 0x5a = 0xe6`이므로 유효한 항목이다. 이 단계의 `key=0x6d`, `salt=0xa7`, 회전 횟수는 1이고 검사할 입력 위치는 3이다. 식을 오른쪽에서 거꾸로 풀면 다음과 같다.

```text
0x56 XOR 0xa7             = 0xf1
ror8(0xf1, 1)             = 0xf8
(0xf8 - 0xe2) mod 256     = 0x16
0x16 XOR 0x6d             = 0x7b = '{'
```

따라서 입력의 네 번째 글자는 `{`이다. 나머지 23단계도 같은 방법으로 역산한다. 표의 `다음 번호`를 따라가면 항목을 읽는 순서가 정해지고, 검사 위치는 매번 5씩 늘어난다. 5와 24는 공약수가 1이므로 24단계 동안 모든 입력 위치를 한 번씩 방문한다. `key`와 `salt`의 갱신식까지 그대로 옮기면 전체 티켓이 결정된다.

## 풀이 코드

첨부 ZIP에서 `last_receipt`를 압축 해제하고 같은 폴더에 아래 코드를 `solve.py`로 저장한다. 표 시작 오프셋 `0x20cb`는 `objdump`의 표 접근 주소와 `.rodata` 덤프에서 확인했다. 코드는 복원한 티켓을 실제 프로그램에 넣어 승인 문구도 검사한다.

### solve.py

```python
from pathlib import Path
import subprocess

def rol8(value, count):
    return ((value << count) | (value >> (8 - count))) & 0xff

def ror8(value, count):
    return ((value >> count) | (value << (8 - count))) & 0xff

binary = Path("last_receipt").read_bytes()
table_offset = 0x20cb
ticket = bytearray(24)
visited = set()

index = 14
position = 3
key = 0x6d
salt = 0xa7

for step in range(24):
    assert 0 <= index < 24 and index not in visited
    visited.add(index)
    offset = table_offset + 4 * index
    next_index, add, target, check = binary[offset:offset + 4]
    assert check == next_index ^ add ^ target ^ 0x5a

    shift = step % 7 + 1
    wanted = target ^ salt
    ticket[position % 24] = ((ror8(wanted, shift) - add) & 0xff) ^ key

    key = (rol8(target ^ key, 1) + step + 0x3d) & 0xff
    salt = (salt + 13) & 0xff
    position += 5
    index = next_index

assert index == 0xff and len(visited) == 24
assert all(0x21 <= value <= 0x7e for value in ticket)

result = subprocess.run(["./last_receipt"], input=bytes(ticket) + b"\n",
                        capture_output=True, check=True)
assert b"Receipt settled." in result.stdout
print(ticket.decode())
print(result.stdout.decode(), end="")
```

실행 결과:

```text
$ python3 solve.py
NVR{Nay_la_flag_that_^^}
LAST RECEIPT / kiosk 05
One ticket, one line. End input to settle.
Receipt settled.
```

## 플래그

```text
NVR{Nay_la_flag_that_^^}
```
