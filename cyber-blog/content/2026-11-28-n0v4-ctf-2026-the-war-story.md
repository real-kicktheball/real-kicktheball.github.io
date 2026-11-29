---
{"title":"The War Story","date":"2026-11-28","category":"ctf","section":["나이츠 프론티어에서 팀을 모아 온라인 CTF 참여하기"],"tags":["N0v4CTF 2026","나이츠 프론티어","crypto"],"summary":"N0v4 CTF 2026 crypto 문제 풀이."}
---

# The War Story

[대회 후기](/posts/2026-11-29-knights-frontier-online-ctf.html)

## 문제와 단서

첨부 `Challenge/Story.txt`는 1918년 전쟁 이야기 끝에 `FIRE SOMME`라고 적는다. `Challenge/Ciphertext.txt`의 글자는 `A`, `D`, `F`, `G`, `V`, `X` 여섯 종류뿐이다. 이 여섯 글자를 이름으로 쓰는 **ADFGVX 암호**를 시도할 근거다. 두 단어는 암호의 두 단계에 쓰는 열쇠로 해석했다. 실제 복호화 결과가 뜻이 통하는 `THEGERMANCRYPTOGRAPHY`가 되는지로 가설을 검증했다.

## 풀이 원리

이 암호는 글자를 두 번 숨긴다. 첫째, 6×6 **암호표**에서 글자 하나를 행·열 표시 두 글자로 바꾼다. 둘째, 그 표시들을 표의 여러 열에 적고 열을 섞는다. 따라서 풀 때는 **열 섞기를 먼저 되돌리고**, 그다음 두 글자를 한 글자로 바꾼다.

열 열쇠는 `SOMME`다. 암호문 42글자를 다섯 열에 넣으면 각 열 길이는 왼쪽부터 9, 9, 8, 8, 8이다. 열을 암호문에서 읽은 순서는 열쇠 글자의 가나다순에 해당하는 `E`, 첫 번째 `M`, 두 번째 `M`, `O`, `S`다. 같은 `M` 두 개는 원래의 왼쪽 순서를 유지한다. 이 순서로 암호문을 잘라 원래 위치에 돌려놓고 가로로 읽으면 다음 중간 문자열이 나온다.

```text
VXGDAGGAAGAFGXFFVAFVAFXVVFVXVDGAAFFFVFGDXV
```

암호표 열쇠는 `FIRE`다. 먼저 `FIRE`의 중복 없는 글자를 적고, 그다음 숫자 `0–9`, 이어서 아직 쓰지 않은 알파벳을 채웠다. 행과 열의 이름은 둘 다 `A D F G V X`다.

| 행＼열 | A | D | F | G | V | X |
| --- | --- | --- | --- | --- | --- | --- |
| A | F | I | R | E | 0 | 1 |
| D | 2 | 3 | 4 | 5 | 6 | 7 |
| F | 8 | 9 | A | B | C | D |
| G | G | H | J | K | L | M |
| V | N | O | P | Q | S | T |
| X | U | V | W | X | Y | Z |

작은 예로 중간 문자열의 첫 두 글자 `VX`는 **V행 X열**을 가리켜 `T`가 된다. 그다음 `GD`는 `H`, `AG`는 `E`다. 따라서 시작이 `THE`가 된다. 같은 방법으로 끝까지 읽으면 `THEGERMANCRYPTOGRAPHY`다.

## 재현 코드

### solve.py

```python
from pathlib import Path

ROOT = Path("Challenge")
ciphertext = (ROOT / "Ciphertext.txt").read_text().strip()
column_key = "SOMME"
square_key = "FIRE"
coordinates = "ADFGVX"

width = len(column_key)
height = (len(ciphertext) + width - 1) // width
remainder = len(ciphertext) % width
lengths = [height if remainder == 0 or i < remainder else height - 1
           for i in range(width)]
columns = [""] * width
offset = 0
for i in sorted(range(width), key=lambda i: (column_key[i], i)):
    columns[i] = ciphertext[offset:offset + lengths[i]]
    offset += lengths[i]
fractionated = "".join(columns[i][row] for row in range(height)
                        for i in range(width) if row < len(columns[i]))

square = "".join(dict.fromkeys(square_key + "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ"))[:36]
plain = "".join(square[coordinates.index(fractionated[i]) * 6
                       + coordinates.index(fractionated[i + 1])]
                for i in range(0, len(fractionated), 2))
print("plaintext:", plain)
print("flag:", "NVR{" + "_".join([plain[:3], plain[3:9], plain[9:]]) + "}")
```

## 결과

첨부 파일로 실행하면 다음과 같이 나온다.

```text
plaintext: THEGERMANCRYPTOGRAPHY
flag: NVR{THE_GERMAN_CRYPTOGRAPHY}
```

평문을 재암호화하면 원본 암호문과 일치한다. 평문 `THEGERMANCRYPTOGRAPHY`의 단어 경계를 밑줄로 구분한 형식이 플랫폼에서 정답 처리됐다.

## 플래그

```text
NVR{THE_GERMAN_CRYPTOGRAPHY}
```
