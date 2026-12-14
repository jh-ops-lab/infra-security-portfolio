# [트러블슈팅 #02] `ifconfig` 실행 시 `command not found` — net-tools 미설치

> **발생** 2026-12-03 (Ubuntu 기본 명령·권한 실습 중) · **환경** Ubuntu 26.04 / 일반 사용자 계정 · **심각도** 🟠 기능 제한 · **분류** 네트워크 도구 · 패키지 관리

## 1. 장애 현상 (Symptom)

네트워크 인터페이스와 IP를 확인하려고 `ifconfig`를 실행했습니다.

```
$ ifconfig
Command 'ifconfig' not found, but can be installed with:
sudo apt install net-tools
```

- 명령이 없다는 안내와 함께 **설치 명령까지** 제안됩니다.
- 네트워크 자체는 정상 동작하고 있었습니다(인터넷·SSH 영향 없음).

## 2. 환경 구성 (Environment)

| 항목 | 값 |
| :--- | :--- |
| OS | Ubuntu 26.04 64bit (VMware Workstation Pro 게스트) |
| 계정 | 일반 사용자 (sudo 사용 가능) |
| 네트워크 | 가상 NAT / 브리지 어댑터 |
| 관련 패키지 | `net-tools` (구형) / `iproute2` (현행 표준) |

## 3. 원인 분석 (Root Cause Analysis)

### 3.1 진단

```
$ which ifconfig
(출력 없음)

$ dpkg -l | grep net-tools
(패키지 없음)

$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> ...
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> ... inet 192.168.x.x/24 ...
```

- `ip a`는 정상 동작하고 `ens33`에 IP까지 잡혀 있습니다. → **네트워크 문제가 아니라 도구 문제**입니다.

### 3.2 원인

- 최신 Ubuntu는 `net-tools` 패키지를 **기본 설치하지 않습니다.**
  `ifconfig`, `route`, `netstat`, `arp` 같은 명령이 여기에 들어 있습니다.
- 대신 `iproute2` 패키지의 `ip` 명령이 표준으로 채택되어 기본 설치됩니다.
- 즉 오래된 문서·강의를 따라 `ifconfig`를 입력하면, 명령이 없는 것이 정상 상태입니다.

## 4. 해결 조치 (Resolution)

### 방법 A — `net-tools` 설치 (기존 명령을 계속 쓰고 싶을 때)

```
$ sudo apt update
$ sudo apt install -y net-tools
```

`apt update`는 패키지 **목록**을 갱신하고, `apt install`이 실제 설치입니다. 두 단계를 구분해야 합니다.

### 방법 B — `ip` 명령으로 대체 (권장, 설치 불필요)

| 예전 명령 | 현행 명령 |
| :--- | :--- |
| `ifconfig` | `ip a` / `ip addr show` |
| `ifconfig ens33 up` | `ip link set ens33 up` |
| `route -n` | `ip r` / `ip route` |
| `netstat -tulnp` | `ss -tulnp` |
| `arp -a` | `ip neigh` |

## 5. 검증 (Verification)

```
$ ifconfig -a
ens33: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
       inet 192.168.x.x  netmask 255.255.255.0  broadcast 192.168.x.255
       ...

$ ip -br a
lo     UNKNOWN  127.0.0.1/8
ens33  UP       192.168.x.x/24
```

설치 후 `ifconfig -a`와 `ip a`가 **같은 IP를 보여주면** 정상입니다. 두 도구가 서로 다른 값을 보여준다면 어댑터가 여러 개이거나 캐시 문제이므로 어댑터 이름을 확인합니다.

## 6. 재발 방지 (Prevention)

- 새로 만든 실습 환경에서는 **먼저 `ip a`로 확인**하는 습관을 들인다. 오래된 강의 자료의 `ifconfig`는 이제 “설치가 필요한 명령”이다.
- 서버 점검 스크립트를 만들 때 `ifconfig` 대신 `ip`를 쓴다. 최소 설치(minimal) 서버에는 `net-tools`가 없는 경우가 많다.
- `command not found`를 만나면 **에러 문구가 알려주는 패키지 이름**을 먼저 확인한다. 대부분의 리눅스는 설치 명령까지 알려준다.

## 7. 배운 점 (Lessons Learned)

- “명령이 없다”와 “네트워크가 안 된다”는 완전히 다른 문제다. `ip a`로 정상 동작을 확인한 순간 원인이 도구 쪽으로 좁혀졌다.
- 리눅스 배포판은 **기본 포함 패키지가 버전마다 바뀐다.** 문서를 그대로 따라 하기 전에 “이 명령이 이 배포판에 기본으로 있는가”를 확인해야 한다.
- `apt update`와 `apt install`을 한 줄에 묶는 습관(`sudo apt update && sudo apt install -y ...`)이 실습 시간을 줄여 준다.
