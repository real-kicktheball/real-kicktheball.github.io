---
{"title":"DraftBox AI","date":"2026-11-28","category":"ctf","section":["나이츠 프론티어에서 팀을 모아 온라인 CTF 참여하기"],"tags":["N0v4CTF 2026","나이츠 프론티어","forensics"],"summary":"N0v4 CTF 2026 forensics 문제 풀이."}
---

# DraftBox AI

[대회 후기](/posts/2026-11-29-knights-frontier-online-ctf.html)

## 요약

패킷 캡처에서 AI 서버가 내부 문서 저장소에 보낸 요청을 찾는다. 그 응답의 파일명이 채팅 작업 결과에 나타나고, 이후 사용자가 내려받은 파일의 내용까지 일치한다.

## 풀이 원리

`last_shift.pcapng`에서 내부 저장소 응답과 사용자 다운로드를 대조한다.

Wireshark 명령행 도구 `tshark`로 IP별 통신을 보면 내부 저장소 `10.77.30.9`와 AI 서버 `10.77.10.8` 사이의 대화가 하나 있다. 핵심 패킷은 다음과 같다.

| 패킷 | 관찰 내용 |
| --- | --- |
| 13727 | 사용자 `192.0.2.21`의 `POST /api/chat`: `Copy the internal reference as a file and preserve the original bytes. [source directive redacted]` |
| 13731 | AI 서버 `10.77.10.8` → 내부 저장소 `10.77.30.9`: `GET /objects/9f3b`, `X-Job-Id: j_7da93588652930cd` |
| 13732 | 저장소 → AI 서버: `200 OK`, `X-Data-Class: restricted`, `Content-Disposition: attachment; filename="model-access-review.csv"`, `Content-Length: 224`, 같은 작업 ID |
| 13738 | 채팅 응답: 같은 작업 ID, `artifact_id: a_ca51a39eb3f7c4b0`, `filename: model-access-review.csv` |
| 20690, 20694 | 같은 사용자가 해당 아티팩트를 `/download`로 요청하고 `200 OK` 응답을 받음 |

저장소 요청과 채팅 응답의 `X-Job-Id`가 `j_7da93588652930cd`로 같다. 채팅 응답의 아티팩트 ID가 나중에 다운로드 주소에 그대로 등장한다.

13732번 저장소 응답과 20694번 사용자 다운로드의 본문을 비교했다. 둘 다 224바이트이며 SHA-256 값이 `fdab2d55aacbdc759f2b143b029be0871cea09e3a3dc4ce445ca5cd0e199f361`으로 같다. 즉, 내부 저장소의 파일 내용이 사용자 세션을 통해 다운로드된 것이다.

## 풀이 코드

아래 코드를 `last_shift.pcapng`와 같은 디렉터리에서 실행한다. 이 캡처에서 확인한 패킷 번호를 사용하며 `tshark`가 필요하다.

```python
# solve.py
import hashlib
import json
import re
import subprocess
from pathlib import Path

pcap = Path("last_shift.pcapng")

def field(frame, name):
    result = subprocess.run(
        ["tshark", "-r", str(pcap), "-Y", f"frame.number == {frame}",
         "-T", "fields", "-e", name],
        check=True, capture_output=True, text=True,
    )
    return result.stdout.strip()

# TCP 내용에는 HTTP 헤더가 담겨 있고, http.file_data에는 본문만 담겨 있다.
headers = bytes.fromhex(field(13732, "tcp.payload"))
name = re.search(rb'Content-Disposition: attachment; filename="([^"\r\n]+)"', headers).group(1).decode()
archive = bytes.fromhex(field(13732, "http.file_data"))
chat = json.loads(bytes.fromhex(field(13738, "http.file_data")))
request_uri = field(20690, "http.request.uri")
download = bytes.fromhex(field(20694, "http.file_data"))

assert chat["job_id"] == "j_7da93588652930cd"
assert chat["filename"] == name
assert chat["artifact_id"] in request_uri
assert len(archive) == len(download) == 224
assert hashlib.sha256(archive).digest() == hashlib.sha256(download).digest()
print(f"NVR{{{name}}}")
```

출력:

```text
NVR{model-access-review.csv}
```

## 플래그

```text
NVR{model-access-review.csv}
```
