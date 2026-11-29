---
{"title":"Ex-lover chat","date":"2026-11-28","category":"ctf","section":["나이츠 프론티어에서 팀을 모아 온라인 CTF 참여하기"],"tags":["N0v4CTF 2026","나이츠 프론티어","forensics"],"summary":"N0v4 CTF 2026 forensics 문제 풀이."}
---

# Ex-lover chat

[대회 후기](/posts/2026-11-29-knights-frontier-online-ctf.html)

## 문제와 단서

전 연인이 `noihenhocu.png`를 보내며 “이 장소를 기억하니? 답은 모든 것이 시작된 곳에 남겨 두었어. 깊이 들여다봐.”라고 말했다. 사진에는 **HOTEL** 간판이 보인다. 원본은 640×480 RGB PNG이며, 일반 화면과 메타데이터에는 답이 보이지 않았다. “깊이 들여다봐”라는 말 때문에 각 화소의 숨은 비트를 확인했다.

## 풀이 원리

빨강 채널의 최하위 비트(`R & 1`)를 흑백 영상으로 만들자 QR 코드의 세 모서리 표식과 격자가 나타났다. QR 코드를 읽으면 `https://q.me-qr.com/rv75ome4`가 나온다. 이 주소는 외부 QR 호스팅 사이트의 페이지로 연결되며, 그 페이지의 `https://qr1.me-qr.com/text/rv75ome4` 링크를 열면 `<p>NVR{ng4y_m4i_3m_d1_l4y_ck0ng}</p>`가 나온다.

## 풀이 코드

`noihenhocu.png`와 같은 디렉터리에서 실행한다. Python 패키지 `Pillow`, `numpy`, `opencv-python-headless`가 필요하다. 코드는 원본 사진에서 QR을 추출한 뒤, QR이 가리키는 외부 페이지의 텍스트를 확인한다.

### solve.py

```python
from urllib.request import Request, urlopen
from PIL import Image
import cv2
import numpy as np
import re

pixels = np.array(Image.open("noihenhocu.png").convert("RGB"))
red_lsb = ((pixels[:, :, 0] & 1) * 255).astype("uint8")
Image.fromarray(red_lsb).save("red_lsb.png")

url, _, _ = cv2.QRCodeDetector().detectAndDecode(red_lsb)
assert url, "QR 코드를 읽지 못했습니다"
print("QR:", url)

def read(url):
    request = Request(url, headers={"User-Agent": "Mozilla/5.0"})
    return urlopen(request, timeout=15).read().decode("utf-8")

landing = read(url)
text_url = re.search(r'href="(https://qr1\.me-qr\.com/text/rv75ome4)"', landing).group(1)
print("Text page:", text_url)
flag = re.search(r"NVR\{[^}]+\}", read(text_url)).group()
print("Flag:", flag)
```

## 결과

실제 실행 출력:

```text
QR: https://q.me-qr.com/rv75ome4
Text page: https://qr1.me-qr.com/text/rv75ome4
Flag: NVR{ng4y_m4i_3m_d1_l4y_ck0ng}
```

## 플래그

```text
NVR{ng4y_m4i_3m_d1_l4y_ck0ng}
```
