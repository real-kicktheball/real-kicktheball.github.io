---
{"title":"The love for Chemistry","date":"2026-11-28","category":"ctf","section":["나이츠 프론티어에서 팀을 모아 온라인 CTF 참여하기"],"tags":["N0v4CTF 2026","나이츠 프론티어","crypto"],"summary":"N0v4 CTF 2026 crypto 문제 풀이."}
---

# The love for Chemistry

[대회 후기](/posts/2026-11-29-knights-frontier-online-ctf.html)

## 문제와 단서

문제 화면에는 `{56-27-7_53-16_9-92-7}`만 적혀 있었다. 제목에 **Chemistry(화학)**가 있고, 수들은 모두 1부터 118 사이였다. 그래서 이 수를 원소의 **원자번호**로 읽어 보았다.

## 풀이 원리

주기율표에서 실제로 확인한 대응은 다음과 같다.

| 원자번호 | 56 | 27 | 7 | 53 | 16 | 9 | 92 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 원소 기호 | Ba | Co | N | I | S | F | U |

작은 예로 `56-27-7`을 왼쪽부터 바꾸면 `Ba` + `Co` + `N` = `BaCoN`이 된다. 이는 영어 단어 *bacon*처럼 읽힌다. 같은 규칙을 나머지 숫자에도 적용하면 `53-16`은 `IS`, `9-92-7`은 `FUN`이다. 밑줄 `_`은 세 단어 사이의 구분자로 그대로 둔다.

원소 기호를 이어 쓰면 `BaCoN_IS_FUN`이 된다. 이 말은 보통 영어 소문자로 `bacon_is_fun`이라고 쓰며, 실제 채점기는 그 소문자 표기를 정답으로 받아들였다.

## 풀이 코드

### solve.py

```python
#!/usr/bin/env python3
clue = "56-27-7_53-16_9-92-7"
symbols = {56: "Ba", 27: "Co", 7: "N", 53: "I", 16: "S", 9: "F", 92: "U"}

words = ["".join(symbols[int(n)] for n in group.split("-")) for group in clue.split("_")]
print("NVR{" + "_".join(words).lower() + "}")
```

## 결과

위 코드를 실행하면 `NVR{bacon_is_fun}`이 나온다. 원소 기호의 정확한 표기 `BaCoN_IS_FUN`으로 먼저 제출했을 때는 오답이었다. 모두 소문자로 바꾼 `NVR{bacon_is_fun}`은 플랫폼에서 `correct:true`와 `+100`을 받았다.

## 플래그

```text
NVR{bacon_is_fun}
```
