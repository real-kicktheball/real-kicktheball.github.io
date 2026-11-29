---
{"title":"AFTERIMAGE","date":"2026-11-28","category":"ctf","section":["나이츠 프론티어에서 팀을 모아 온라인 CTF 참여하기"],"tags":["N0v4CTF 2026","나이츠 프론티어","reverse"],"summary":"N0v4 CTF 2026 reverse 문제 풀이."}
---

# AFTERIMAGE

[대회 후기](/posts/2026-11-29-knights-frontier-online-ctf.html)

## 문제와 증거

첨부 ZIP에는 실행 파일 `afterimage`와 기록 파일 `archive.rpl`이 있다. 프로그램은 16글자 티켓을 검사하며, 올바른 입력에는 `Replay authenticated.`를 출력한다.

## 분석

실행 프로그램을 분석하니 16글자를 네 개의 32비트 숫자로 묶은 뒤, `archive.rpl`에 적힌 변환을 **48번** 적용한다. 마지막 네 숫자가 기록 파일 머리에 있는 목표 숫자와 같으면 통과한다. 즉, 티켓을 바로 알아맞히는 대신 **최종 결과에서 변환을 거꾸로 되돌리면** 처음 티켓을 찾을 수 있다.

변환에 쓰인 덧셈, XOR, 비트 회전, 숫자 교환을 역순으로 되돌린다.

## 역연산에서 주의할 점

1. 단계마다 0~7 연산 번호를 섞으므로 기록의 번호를 실제 연산에 맞게 변환한다.
2. 기록에는 두 갈래의 명령이 있다. 현재 숫자의 특정 비트가 0인지 1인지에 따라 한 갈래만 사용한다. 거꾸로 풀 때 두 갈래를 각각 시험하고, 되돌린 숫자로 해당 갈래가 선택됐는지 다시 확인했다. 48단계 모두 이전 상태가 정확히 하나씩 남았다.
3. 연산과 번호표 갱신을 모두 32비트로 처리한다.

## 풀이 코드

원본 `archive.rpl`과 `afterimage`를 `extracted/`에 두고 아래 코드를 `solve.py`로 저장한다.

```python
#!/usr/bin/env python3
"""Invert the AFTERIMAGE replay transform from the supplied archive."""
from pathlib import Path
import struct
import subprocess

DATA=Path(__file__).parent/'extracted/archive.rpl'
b=DATA.read_bytes();M=0xffffffff
seed=struct.unpack_from('<I',b,0x10)[0]
target=list(struct.unpack_from('<4I',b,0x18))

def rol(x,n):
 n%=32;return ((x<<n)|(x>>(32-n)))&M if n else x&M

def ror(x,n):
 n%=32;return ((x>>n)|(x<<(32-n)))&M if n else x&M

def xs(x):
 x^=(x<<13)&M;x^=x>>17;x^=(x<<5)&M;return x&M

def maps(roundno):
 x=((roundno*0x9e3779b9)^seed)&M
 a=list(range(8));c=list(range(4))
 for arr in (a,c):
  for i in range(len(arr)-1,0,-1):
   x=xs(x);j=x%(i+1);arr[i],arr[j]=arr[j],arr[i]
 return a,c

def decode(roundno,branch):
 rec=b[0x28+(roundno-1)*0x88:0x28+roundno*0x88]
 n,bit,shift,ind=rec[:4];ind&=3
 k=((0 if branch else 0xa1cda054)-0x6b2fb645)&M
 x=((roundno*0xd1b54a35)^seed^k)&M
 enc=rec[8+64*branch:8+64*(branch+1)]
 dec=bytearray()
 for byte in enc:
  x=xs(x);dec.append(byte^(x&255))
 ops=[]
 for i in range(8):
  op,d,s,rot,imm=struct.unpack_from('<BBBBI',dec,i*8)
  ops.append((op,d,s,rot,imm))
 return (n,bit,shift,ind,struct.unpack_from('<I',rec,4)[0],ops)

def inverse_op(st,op,d,s,rot,imm):
 st=st[:]
 if op==0: st[d]=(st[d]-(imm^st[s]))&M
 elif op==1: st[d]^=rol((imm+st[s])&M,rot)
 elif op==2: st[d]=ror(st[d],rot)
 elif op==3: st[d]=(st[d]*pow(imm|1,-1,1<<32))&M
 elif op==4: st[d],st[s]=st[s],st[d]
 elif op==5:
  old_s=st[s]^rol(st[d],(rot%31)+1)
  st[d]=(st[d]-(rol(old_s,rot)^imm))&M
  st[s]=old_s
 elif op==6: st[d]=int.from_bytes((st[d]^imm).to_bytes(4,'little')[::-1],'little')
 elif op==7: st[d]^=imm
 else: raise ValueError(op)
 return st

def inv_round(output,roundno,branch):
 a,c=maps(roundno)
 n,bit,shift,ind,imm,ops=decode(roundno,branch)
 if n>3 or bit>31 or not(1<=shift<=31): return None
 if (b[0x28+(roundno-1)*0x88+3]&0xfc)!=0xa4:return None
 t=c[n];s=c[ind]
 if t==s:return None
 # Undo the final pshufd 0x72: output = [pre[2],pre[0],pre[3],pre[1]]
 st=[output[1],output[3],output[0],output[2]]
 # Undo the final subtraction with the post-operations source value.
 st[t]=(st[t]+rol(st[s],shift))&M
 # Decode and invert eight opcodes in reverse order.
 for op,di,si,rot,val in reversed(ops):
  if not(0<=op<=7 and 0<=di<=3 and 0<=si<=3 and 1<=rot<=31):return None
  d=c[di];src=c[si]
  if d==src or d==t or src==t:return None
  st=inverse_op(st,a[op],d,src,rot,val)
 # The other side of the initial addition.
 premix=st[:]
 premix[t]=(st[t]-rol(st[s],shift))&M
 # Branch selection was computed from the mixed state.
 val=(imm^st[t]^rol(st[t],shift))&M
 observed=(val>>bit)&1
 if observed!=branch:return None
 return premix

if __name__ == "__main__":
 states={tuple(target):''}
 for r in range(48,0,-1):
  new={}
  for state,path in states.items():
   for branch in (0,1):
    prev=inv_round(list(state),r,branch)
    if prev is not None:new[tuple(prev)]=str(branch)+path
  states=new
  print('round',r,'states',len(states),flush=True)
  if not states:break
 for st,path in states.items():
  raw=b''.join(x.to_bytes(4,'little') for x in st)
  print('candidate',raw,'branches',path)
 if len(raw)==16 and all(0x21<=x<=0x7e for x in raw):
  proc=subprocess.run([str(Path(__file__).parent/'extracted/afterimage'),str(DATA)],input=raw+b'\n',capture_output=True,check=False)
  print('binary proof:',proc.stdout.decode(errors='replace').strip().splitlines()[-1])
  assert proc.returncode==0 and b'Replay authenticated.' in proc.stdout
```

`python3 solve.py`로 실행한다.

핵심 출력:

```text
round 1 states 1
candidate b'NVR{CR7_la_GOAT}'
binary proof: Replay authenticated.
```

## 플래그

```text
NVR{CR7_la_GOAT}
```
