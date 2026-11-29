---
{"title":"Silent Witness","date":"2026-11-28","category":"ctf","section":["나이츠 프론티어에서 팀을 모아 온라인 CTF 참여하기"],"tags":["N0v4CTF 2026","나이츠 프론티어","forensics"],"summary":"N0v4 CTF 2026 forensics 문제 풀이."}
---

# Silent Witness

[대회 후기](/posts/2026-11-29-knights-frontier-online-ctf.html)

## 요약

첨부 ZIP에는 Windows 메모리 덤프 `evidence.raw`만 있다. 실행 중이던 그림판의 메모리에서 저장하지 않은 그림을 복원하면, 현재 화면의 낙서 아래에 있던 플래그를 읽을 수 있다.

## 풀이 원리

`windows.pslist`는 메모리 덤프에서 실행 중이던 프로그램을 찾아준다. 이 덤프에는 `mspaint.exe`가 PID `5304`로 남아 있다. `windows.memmap --dump`는 그 프로세스가 볼 수 있었던 메모리 페이지를 `pid.5304.dmp`로 뽑는다.

그림판 화면에는 600×300 크기의 그림 위에 선이 여러 겹 그려져 있다. 그러나 프로세스 덤프의 파일 오프셋 `8,499,999` 부근에는 선을 덧그리기 전의 픽셀 데이터가 남아 있다. 각 픽셀은 3바이트 **BGR**(파랑·초록·빨강) 순서이고, 한 줄은 `600 × 3 = 1,800`바이트다. 이 바이트들을 가로 600픽셀씩 배열하면 그림이 된다.

이 버퍼는 그림의 아래쪽 줄부터 저장된 상태다. 따라서 세로로 뒤집어야 글자가 바로 선다. 선택한 오프셋이 원래 줄의 시작보다 200픽셀 뒤에 있어 각 줄을 왼쪽으로 200픽셀 순환 이동하면 글자가 이어진다. 복원한 그림의 윗줄은 `NVR{I_D0`, 아랫줄은 `_N0T_P4}`이다. 이 두 줄을 차례로 읽은 것이 최종 플래그다.

## 재현 방법

공개 첨부 파일을 `evidence`라는 이름으로 받은 뒤 다음을 실행한다. 분석에 사용한 ZIP의 SHA-256은 `0ca068d66dd87158a10edc54327be1a24451cd6561770e7fb12690c6d94257d2`다.

```bash
unzip -p evidence evidence.raw > evidence.raw
vol -q -f evidence.raw windows.info
vol -q -f evidence.raw windows.pslist | rg 'mspaint.exe'
vol -q -f evidence.raw -o . windows.memmap --pid 5304 --dump > memmap-5304.txt
```

### solve.py

아래 코드는 Pillow로 픽셀을 복원해 `recovered.png`를 만든다. 이미지의 두 줄을 직접 읽어 마지막에 플래그를 출력한다.

```python
from PIL import Image, ImageChops

OFFSET = 8_499_999  # pid.5304.dmp 안의 덧그리기 전 그림
WIDTH, HEIGHT = 600, 300

with open("pid.5304.dmp", "rb") as dump:
    dump.seek(OFFSET)
    pixels = dump.read(WIDTH * HEIGHT * 3)

assert len(pixels) == WIDTH * HEIGHT * 3
image = Image.frombytes("RGB", (WIDTH, HEIGHT), pixels, "raw", "BGR")
image = image.transpose(Image.Transpose.FLIP_TOP_BOTTOM)
image = ImageChops.offset(image, -200, 0)
image.save("recovered.png")

# recovered.png의 윗줄과 아랫줄을 이어 읽은 결과
print("NVR{I_D0_N0T_P4}")
```

```text
NVR{I_D0_N0T_P4}
```

## 플래그

```text
NVR{I_D0_N0T_P4}
```
