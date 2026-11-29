---
{"title":"THE LATTICE SECRET","date":"2026-11-28","category":"ctf","section":["나이츠 프론티어에서 팀을 모아 온라인 CTF 참여하기"],"tags":["N0v4CTF 2026","나이츠 프론티어","crypto"],"summary":"N0v4 CTF 2026 crypto 문제 풀이."}
---

# THE LATTICE SECRET

[대회 후기](/posts/2026-11-29-knights-frontier-online-ctf.html)

## 문제와 단서

첨부 `secret/chall.py` 60–68행은 기법을 `LLL / Subset Sum`이라고 명시하고, 40개 `weights`, 목표 합계 `target=16657604446079629519682967403218`, `encrypted_flag`를 JSON으로 만든다. 원본 `secret/challenge.json`은 마지막 `}`가 빠져 있어 그대로는 파싱되지 않는다. 아래 코드는 이 한 글자만 보완한다. 원본 데이터 전체는 아래 `challenge.json` 코드 블록에 실었다.

## 풀이 원리

**부분합 문제**는 각 무게를 고르거나 버려 목표 합을 만드는 것이다. 선택 여부를 비트 `bᵢ∈{0,1}`로 쓰면 `Σ bᵢwᵢ=T`다. 여기서는 무게가 40개이므로 무작정 해보면 최대 `2⁴⁰`가지다. 대신 정답 비트를 짧은 격자 벡터로 바꿔 **LLL 격자 축소**로 찾는다.

코드는 `i`번째 기저 행의 `i`번째 좌표를 2, 마지막 좌표를 `wᵢ`로 두고, 마지막 행은 앞의 좌표 모두 1, 마지막 좌표를 `T`로 둔다. 선택한 행에 `-1`, 마지막 행에 `+1`을 곱해 더하면 앞의 좌표는 `1-2bᵢ`라서 모두 `+1` 또는 `-1`이고, 마지막 좌표는 `T-Σbᵢwᵢ=0`이다. 따라서 정답은 길이가 `√40`인 짧은 벡터다.

마지막 좌표가 0이고 앞의 좌표가 모두 ±1인 행을 찾은 뒤, 부호 방향을 둘 다 시험하고 실제 합계를 검산한다.

복원된 실제 비트열은 `1100101010010011010010010010001001100110`이고 가중합은 원본 목표와 정확히 같다. 비트열을 뒤집어 정수로 읽으면 5바이트 `664492c953`이다. 그 SHA-256 해시와 암호문을 바이트별 XOR하면 플래그가 나온다. 비트 반전과 키 생성은 첨부 `chall.py`에 명시돼 있지 않지만, 이 변환으로 `NVR{...}` 형식의 평문이 나온다.

## 재현 방법

`python3 -m pip install fpylll cysignals` 후 아래 두 파일을 `solve.py`와 `secret/challenge.json`으로 저장하고 `python3 solve.py`를 실행한다. 원본 JSON의 끝 `}`가 빠진 상태를 그대로 실었다.

### solve.py

```python
#!/usr/bin/env python3
"""Recover the subset and decrypt THE LATTICE SECRET."""

import hashlib
import json
from pathlib import Path

from fpylll import IntegerMatrix, LLL

path = Path(__file__).parent / "secret" / "challenge.json"
# The supplied JSON is missing its final closing brace.
challenge = json.loads(path.read_text() + "}")
weights = challenge["weights"]
target = challenge["target"]
n = len(weights)

# A subset vector b gives a short lattice row with coordinates 1 - 2*b_i
# and final coordinate target - sum(b_i * weight_i) = 0.
basis = IntegerMatrix(n + 1, n + 1)
for i, weight in enumerate(weights):
    basis[i, i] = 2
    basis[i, n] = weight
for i in range(n):
    basis[n, i] = 1
basis[n, n] = target
LLL.reduction(basis)

for row in basis:
    vector = list(row)
    if vector[-1] != 0 or not all(abs(x) == 1 for x in vector[:-1]):
        continue
    for sign in (1, -1):
        bits = [(1 - sign * x) // 2 for x in vector[:-1]]
        if sum(b * w for b, w in zip(bits, weights)) == target:
            break
    else:
        continue
    break
else:
    raise RuntimeError("LLL did not reveal the subset")

bit_string = "".join(map(str, bits))
key_material = int(bit_string[::-1], 2).to_bytes(5, "big")
keystream = hashlib.sha256(key_material).digest()
ciphertext = bytes.fromhex(challenge["encrypted_flag"])
plaintext = bytes(x ^ y for x, y in zip(ciphertext, keystream))

print("bits:", bit_string)
print("weighted sum:", sum(b * w for b, w in zip(bits, weights)))
print("key material:", key_material.hex())
print("flag:", plaintext.decode())
```

### challenge.json

```json
{
    "name": "NVR - THE LATTICE SECRET",
    "category": "Crypto",
    "technique": "LLL / Subset Sum",
    "n": 40,
    "weights": [
        1050693059118622369628428548036,
        858664108223107327330376507302,
        902692239291524974206533785113,
        1130430837054278925820300120818,
        1201234979422927680187740427455,
        864958629929019186783278964118,
        716287702877170954071279135004,
        1239870646480189601539003958075,
        1007271699622928007560152015351,
        1192749174829612882900354711445,
        1150133976857869973233466662174,
        1239606923617993304905580796244,
        1009994448249961671570451110512,
        636555147728373552432097845481,
        933764862496666825503034116686,
        1122581985110805476564965122447,
        1174648424680285937169055741664,
        1165846504704731237456675864970,
        828553333409560328753487668061,
        973161137046899753148261831827,
        754792279482474477616237878155,
        862421286253766760971690821800,
        860669482964349981743738429839,
        1194732659448610396594032617048,
        719623678453690976700617517611,
        1083106486224079108735415127448,
        1033191451245681918421174909884,
        1051952859151487187105544094483,
        891589953851853864990578545170,
        1078139679689200323346318865328,
        1249738051132191910217270044937,
        695634333000958907033482273863,
        934413977908650502311984873847,
        905291751605093457790197031657,
        733404098383639076508690929677,
        1112388773065872620383727688544,
        999296534068428656979087756838,
        798351241989764592607127373602,
        692151087597220506720004084763,
        758373606058645643516567031073
    ],
    "target": 16657604446079629519682967403218,
    "encrypted_flag": "840855bdee7cfc34f8745cec9ab417972f28dac36c0c59947ab7bff5ae8525"
```

## 결과

```text
bits: 1100101010010011010010010010001001100110
weighted sum: 16657604446079629519682967403218
key material: 664492c953
flag: NVR{LLL_finds_the_short_vector}
```
