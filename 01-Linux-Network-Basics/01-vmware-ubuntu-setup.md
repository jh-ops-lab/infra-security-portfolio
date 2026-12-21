# 01. VMware + Ubuntu 실습 환경 구축

> **실습일** 2026-12-01 · **진도** 1강 (가상환경 설치 및 리눅스 부팅 확인)
> **목표** 호스트(Windows)와 분리된 리눅스 실습 환경을 만들고, 언제든 초기 상태로 되돌릴 수 있게 준비한다.

## 1. 실습 환경 스펙

| 항목 | 값 |
| :--- | :--- |
| Host OS | Windows |
| 가상화 도구 | VMware Workstation Pro |
| Guest OS | Ubuntu 26.04 64bit |
| 가상머신 저장 경로 | `C:\VM\Linux` |
| 스냅샷 | 클린 설치 상태 1회 저장 완료 |

가상머신의 디스크는 **호스트와 분리된 파일**로 저장되므로, 실습 중 시스템을 망가뜨려도 호스트에는 영향이 없습니다.
그래도 “되돌릴 지점”을 만들어 두지 않으면 매번 재설치해야 하므로, 설치 직후 **스냅샷**을 먼저 뜹니다.

## 2. 구축 절차

### 2.1 설치 이미지 준비

1. Ubuntu 공식 사이트에서 **64bit Desktop ISO**를 내려받습니다.
2. 저장 위치는 가상머신 폴더(`C:\VM\Linux`)와 분리해 두는 편이 관리에 좋습니다.
   ISO를 가상머신 폴더 안에 두면 나중에 “ISO가 연결된 채로 부팅되는 문제”와 섞이기 쉽습니다.

### 2.2 가상머신 생성

1. VMware Workstation Pro → **Create a New Virtual Machine**
2. 설치 방식은 **Installer disc image file (iso)** 를 선택하고 내려받은 ISO를 지정합니다.
3. Guest OS 종류는 **Linux → Ubuntu 64-bit**로 선택합니다.
4. 가상머신 이름과 위치를 정합니다. (예: `C:\VM\Linux\ubuntu-lab`)
5. 디스크는 **Store virtual disk as a single file** 로 두면 스냅샷·복사가 단순해집니다.

> CPU·메모리·디스크 용량은 호스트 사양에 맞춰 조정합니다.
> 이 실습의 목적은 “리눅스 명령과 서비스 운영”이므로, 호스트가 버티는 선에서 메모리를 넉넉히 주는 편이 설치와 부팅이 빠릅니다.

### 2.3 Ubuntu 설치

1. 가상머신을 켜고 언어·키보드 레이아웃을 선택합니다.
2. 설치 형식은 **Erase disk and install Ubuntu**를 선택합니다.
   — 이 디스크는 가상 디스크이므로 호스트의 실제 디스크에는 영향이 없습니다.
3. 사용자 계정을 만듭니다. 이 계정이 이후 실습의 **일반 사용자 계정**이 됩니다.
4. 설치가 끝나면 재부팅합니다.

### 2.4 스냅샷 저장 (가장 먼저 할 일)

설치가 끝난 직후, 아무 설정도 바꾸기 전에 스냅샷을 저장합니다.

```
VMware Workstation Pro → 가상머신 선택 → 마우스 우클릭 → Snapshot → Take Snapshot
```

이름은 `clean-install` 처럼 목적이 드러나게 붙입니다.
이후 실습이 꼬이면 **Snapshot Manager**에서 이 지점으로 되돌리면 됩니다.

### 2.5 부팅 확인

가상머신에 로그인한 뒤 아래 명령으로 환경을 확인합니다.

```
# 커널과 아키텍처 확인
uname -a

# 배포판 버전 확인
lsb_release -a

# 네트워크 인터페이스와 IP 확인 (최신 리눅스 표준)
ip a

# 디스크와 파일 시스템 확인
df -h
```

`ip a`에서 `lo`(루프백) 외에 `ens33` 같은 인터페이스가 `state UP`으로 보이고 IP가 잡혀 있으면 네트워크까지 정상입니다.

## 3. 설치 직후 겪은 문제

| 증상 | 원인 | 조치 | 보고서 |
| :--- | :--- | :--- | :--- |
| 부팅할 때마다 `Try or Install Ubuntu` 설치 메뉴가 반복 | 가상 CD/DVD 드라이브에 설치 ISO가 계속 연결됨 | 완전 종료 후 CD/DVD에서 `Connect at power on` 해제 | [03번 보고서](../03-Troubleshooting-Reports/03-vmware-iso-boot-loop.md) |
| 부팅 로그에 `SMBus Host Controller not enabled!` | 가상머신에 없는 하드웨어 센서를 커널이 찾는 정상 메시지 | 조치 불필요, 무시 | [04번 보고서](../03-Troubleshooting-Reports/04-ubuntu-smbus-kernel-message.md) |
| `ifconfig` 실행 시 `command not found` | 최신 Ubuntu는 `net-tools` 기본 미설치 | `sudo apt install -y net-tools` 또는 `ip a` 사용 | [02번 보고서](../03-Troubleshooting-Reports/02-ifconfig-not-found-net-tools.md) |

## 4. 배운 점

- **스냅샷은 “설치의 일부”다.** 설치가 끝났다고 끝이 아니라, 되돌릴 지점을 만든 순간이 실습 환경 구축의 끝이다.
- **가상머신도 물리 서버와 같은 순서로 확인한다.** 부팅 → 계정 → 커널/배포판 → 네트워크 → 디스크.
- **ISO 연결 상태는 부팅 순서를 바꾼다.** CD/DVD에 설치 이미지가 물려 있으면, 디스크로 부팅해야 할 차례에도 설치 프로그램이 먼저 뜬다.

## 다음 단계

- 설치 직후 겪은 문제는 [`03-Troubleshooting-Reports`](../03-Troubleshooting-Reports)에서 원인과 조치까지 정리합니다.
- 명령어·파일 시스템·사용자 관리 강의 필기는 Notion 학습 노트에 이어서 정리합니다.
