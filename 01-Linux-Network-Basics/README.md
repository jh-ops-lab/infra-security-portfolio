# 01 · 리눅스·네트워크 기초

리눅스마스터 2급(2701회)과 네트워크관리사 2급을 준비하며 실제로 실습한 내용을 정리합니다.
개념을 먼저 외우지 않고, **가상머신에서 직접 실행한 결과**를 기준으로 기록합니다.

## 실습 환경

| 구분 | 내용 |
| :--- | :--- |
| Host OS | Windows |
| 가상화 도구 | VMware Workstation Pro |
| Guest OS | Ubuntu 26.04 64bit |
| 저장 경로 | `C:\VM\Linux` |
| 기준 스냅샷 | 클린 설치 직후 1회 저장 |

## 목차

| # | 문서 | 다루는 내용 |
| :--- | :--- | :--- |
| 01 | [VMware + Ubuntu 실습 환경 구축](./01-vmware-ubuntu-setup.md) | 가상머신 생성, Ubuntu 설치, 스냅샷, 설치 후 네트워크 확인 |
| 02 | [기본 명령어와 권한](./02-linux-basic-commands-permissions.md) | `sudo`와 `root`, `mkdir -p`, `apt`, 권한 상승과 복귀, 텍스트 처리 명령 |
| 03 | [파일 시스템과 inode·링크](./03-filesystem-fhs-inode-links.md) | FHS 디렉터리 구조, 파일 유형, 절대/상대 경로, `cp`·`mv`·`rm`, 하드 링크와 심볼릭 링크 |
| 04 | [사용자 관리](./04-user-management.md) | `useradd`·`adduser`, `passwd`, `userdel`, `su`, `usermod`, `chage`, `/etc/passwd`·`/etc/shadow`·`/etc/group`, 그룹 관리, 사용자 조회 |

## 함께 볼 기록

- 실습 중 만난 오류는 [`03-Troubleshooting-Reports`](../03-Troubleshooting-Reports)에 원인·조치까지 정리합니다.
  - [VMware 설치 화면 반복](../03-Troubleshooting-Reports/03-vmware-iso-boot-loop.md)
  - [`mkdir -p /test-a/test-b` 권한 거부](../03-Troubleshooting-Reports/01-mkdir-permission-denied.md)
  - [`ifconfig: command not found`](../03-Troubleshooting-Reports/02-ifconfig-not-found-net-tools.md)
  - [`SMBus Host Controller not enabled!`](../03-Troubleshooting-Reports/04-ubuntu-smbus-kernel-message.md)

## 학습 메모

- **명령은 “무엇을 하는지”보다 “어디에 적용되는지”가 먼저다.** 경로가 절대 경로인지 상대 경로인지에 따라 같은 명령이 실패한다.
- **권한 문제는 대부분 경로에서 시작한다.** `/`로 시작하는 경로는 시스템 루트이며, 일반 사용자에게는 쓰기 권한이 없다.
- **최신 리눅스는 `net-tools`가 기본 설치가 아니다.** `ifconfig` 대신 `ip` 명령을 먼저 익히는 편이 낫다.
- **계정의 실체는 `/etc/passwd`에 있다.** 홈 디렉터리 목록(`ls /home`)과 계정 목록은 다르며, 삭제 확인은 `id`로 한다.
