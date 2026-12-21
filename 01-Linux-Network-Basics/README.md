# 01 · 리눅스·네트워크 기초

리눅스마스터 2급(2701회)과 네트워크관리사 2급을 준비하며 실제로 구축·실습한 내용을 정리합니다.
강의 필기(명령어·파일 시스템·사용자 관리 등)는 Notion 학습 노트에 정리하고, 이 폴더에는 **가상머신에서 직접 구축한 실습 환경 기록**만 남깁니다.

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

## 함께 볼 기록

- 실습 중 만난 오류는 [`03-Troubleshooting-Reports`](../03-Troubleshooting-Reports)에 원인·조치까지 정리합니다.
  - [VMware 설치 화면 반복](../03-Troubleshooting-Reports/03-vmware-iso-boot-loop.md)
  - [`mkdir -p /test-a/test-b` 권한 거부](../03-Troubleshooting-Reports/01-mkdir-permission-denied.md)
  - [`ifconfig: command not found`](../03-Troubleshooting-Reports/02-ifconfig-not-found-net-tools.md)
  - [`SMBus Host Controller not enabled!`](../03-Troubleshooting-Reports/04-ubuntu-smbus-kernel-message.md)

## 학습 메모

- **스냅샷은 “설치의 일부”다.** 설치가 끝난 직후, 아무 설정도 바꾸기 전에 되돌릴 지점을 만들어 둔다.
- **가상머신도 물리 서버와 같은 순서로 확인한다.** 부팅 → 계정 → 커널/배포판 → 네트워크 → 디스크.
- **ISO 연결 상태는 부팅 순서를 바꾼다.** CD/DVD에 설치 이미지가 물려 있으면 디스크로 부팅해야 할 차례에도 설치 프로그램이 먼저 뜬다.
- **최신 리눅스는 `net-tools`가 기본 설치가 아니다.** `ifconfig` 대신 `ip` 명령을 먼저 익히는 편이 낫다.
