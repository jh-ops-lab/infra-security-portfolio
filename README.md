# 인프라·보안 포트폴리오

> 인프라·보안 기술지원(Technical Support)에서 클라우드 엔지니어(AWS)로 성장하며,
> 직접 구축하고 부순 경험을 **현상 → 원인 → 조치 → 재발 방지** 순서의 기록으로 남깁니다.

리눅스와 네트워크를 책으로만 읽지 않고 가상머신 위에서 직접 부딪히며 익히고,
홈랩(HomeLab)을 세우고 운영하면서 만난 장애를 분석해 보고서로 정리합니다.
기술지원 현장에서 필요한 “증상을 읽고 원인을 좁히는 힘”을 쌓는 것이 이 저장소의 목적입니다.

---

## 🎯 목표 직무

| 단계 | 직무 | 핵심 역량 |
| :--- | :--- | :--- |
| **현재** | 인프라·보안 **기술지원 (Technical Support)** | 리눅스 서버 운영·장애 대응, TCP/IP와 방화벽 정책, 패킷 분석, 모니터링 |
| **목표** | **클라우드 엔지니어 (AWS)** | AWS 핵심 서비스 운영, 보안·가용성·비용을 함께 고려한 아키텍처 설계 |

## 🖥 실습 환경 (Lab Environment)

모든 실습과 장애 분석은 아래 환경에서 수행했습니다.

| 구분 | 내용 |
| :--- | :--- |
| **Host OS** | Windows (가상화 호스트) |
| **가상화 도구** | VMware Workstation Pro |
| **Guest OS** | Ubuntu 26.04 64bit |
| **가상머신 저장 경로** | `C:\VM\Linux` |
| **기준 스냅샷** | 클린 설치 직후 1회 저장 — 실습 중 장애 발생 시 즉시 초기 상태로 복구 |
| **작업 계정** | 일반 사용자 계정으로 작업, 필요할 때만 `sudo`로 관리자 권한 상승 |

> 실습은 “무엇이든 되돌릴 수 있는 상태”에서 시작합니다.
> 설정을 바꾸는 실습일수록 스냅샷을 먼저 확인하고 진행합니다.

## 📅 자격증 로드맵 (2026.12 ~ 2027.05)

| 기간 | 자격증 | 일정 | 학습 목표 |
| :--- | :--- | :--- | :--- |
| 2026.12 ~ 2027.03 | **리눅스마스터 2급** (2701회) | 1차 2027-01-30 / 2차 2027-03-13 | 리눅스 명령어와 시스템 관리, 사용자·권한, 파일 시스템, 서비스 운영 |
| 2027.02 ~ 2027.03 | **네트워크관리사 2급** (2027년 1회차) | 2월 필기 / 3월 실기 | 네트워크 구조와 프로토콜, 장비 설정, 문제 해결 |
| 2027.04 ~ 2027.05 | **AWS Certified Solutions Architect – Associate (SAA)** | 2027년 상반기 | AWS 핵심 서비스와 보안·가용성·비용을 고려한 아키텍처 설계 |

※ 2027년 출제 기준이 커널 5.x 이상, RHEL/Rocky Linux 9 · Ubuntu 22.04 이상으로 바뀌므로
설정 파일 경로(NetworkManager keyfile, netplan 등) 차이를 함께 정리합니다.
※ 실제 시험 일정에 따라 학습 및 응시 시기는 조정합니다.

## 📂 저장소 구성

| 폴더 | 설명 | 문서 |
| :--- | :--- | :--- |
| [`01-Linux-Network-Basics`](./01-Linux-Network-Basics) | 리눅스 운영·네트워크 기초 실습 기록 | 4편 |
| [`02-HomeLab-Architecture`](./02-HomeLab-Architecture) | 홈랩 구성도, 가상화 환경, 시스템 설계 | 목차 |
| [`03-Troubleshooting-Reports`](./03-Troubleshooting-Reports) | 장애 현상·원인 분석·조치·재발 방지 보고서 | 4편 |
| [`04-AWS-Cloud-Lab`](./04-AWS-Cloud-Lab) | AWS 서비스 실습, 클라우드 아키텍처와 보안 설정 | 목차 |
| [`05-Automation-Scripts`](./05-Automation-Scripts) | 반복 운영·점검 작업을 줄이는 자동화 스크립트 | 목차 |

### 01 · 리눅스·네트워크 기초

- [01. VMware + Ubuntu 실습 환경 구축](./01-Linux-Network-Basics/01-vmware-ubuntu-setup.md)
- [02. 기본 명령어와 권한 — `sudo`, `mkdir -p`, 패키지 관리](./01-Linux-Network-Basics/02-linux-basic-commands-permissions.md)
- [03. 파일 시스템(FHS)과 inode·링크](./01-Linux-Network-Basics/03-filesystem-fhs-inode-links.md)
- [04. 사용자 관리 — `useradd`·`userdel`·`passwd`, 계정·그룹 관련 파일](./01-Linux-Network-Basics/04-user-management.md)

### 03 · 트러블슈팅 보고서

- [01. `mkdir -p /test-a/test-b` — Permission denied](./03-Troubleshooting-Reports/01-mkdir-permission-denied.md)
- [02. `ifconfig: command not found` — net-tools 미설치](./03-Troubleshooting-Reports/02-ifconfig-not-found-net-tools.md)
- [03. VMware 가상머신 부팅 시 설치 화면 반복](./03-Troubleshooting-Reports/03-vmware-iso-boot-loop.md)
- [04. 부팅 로그의 `SMBus Host Controller not enabled!`](./03-Troubleshooting-Reports/04-ubuntu-smbus-kernel-message.md)

## 🧾 기록 원칙

1. **현상** — 에러 메시지와 화면을 그대로 남긴다. 요약하지 않는다.
2. **환경** — OS·IP·포트·방화벽처럼 재현에 필요한 조건을 먼저 밝힌다.
3. **원인** — 추측이 아니라 진단 명령과 로그로 뒷받침한다.
4. **조치** — 실제로 실행한 명령과 설정 변경을 그대로 옮긴다.
5. **재발 방지·배운 점** — 같은 문제를 두 번 겪지 않기 위한 한 줄을 반드시 더한다.

---

## 💼 기존 개발·배포 프로젝트

인프라로 방향을 옮기기 전, 백엔드 개발과 배포를 팀 프로젝트로 경험했습니다.
운영·배포 환경에서 무엇이 문제가 되는지를 몸으로 익힌 경험이 지금의 기술지원 학습 방향으로 이어졌습니다.

### 가지마켓 (`gaji_market`) — 4인 팀 프로젝트, **팀장**

| 항목 | 내용 |
| :--- | :--- |
| **저장소** | [jh-ops-lab/gaji_market](https://github.com/jh-ops-lab/gaji_market) |
| **기간** | 2023.08.22 ~ 2023.10.30 (설계 · 구현/테스트 · 발표) |
| **인원** | 4명 — **팀장 김종호**, 팀원 천영준 · 신정훈 · 백의헌 |
| **한 줄 소개** | Spring 기반 중고거래 플랫폼 (상품 등록·검색, 결제, 실시간 채팅, 관리자) |
| **담당** | 팀장 / **실시간 채팅 파트 구현** — WebSocket·STOMP 설정(`@EnableWebSocketMessageBroker`, 엔드포인트 `/chat`), 채팅 컨트롤러·핸들러, 채팅방·메시지 DTO/DAO/Service, Spring Security·소켓 의존성 구성, README 정리 |
| **백엔드** | Java 11, Spring Framework 5.3.19, Spring Security 5.7.5, MyBatis 3.5.9, JSP/JSTL, Tomcat 9 |
| **데이터베이스** | Oracle 21c |
| **실시간 통신** | WebSocket + STOMP (`/pub` 발행, `/chat` 엔드포인트) |
| **외부 연동** | 아임포트 결제, Kakao Map · 우편번호, Cloudinary, Gmail SMTP |
| **배포** | **AWS EC2** (현재 서버 종료) |
| **커밋** | 전체 **686**커밋 중 **144**커밋 |

> 팀장으로 일정과 역할을 나누고, 팀에서 가장 상태 관리가 까다로운 실시간 채팅 파트를 맡았습니다.
> 세션 기반 인증과 STOMP 메시지 흐름을 함께 다루면서, “동작하는 코드”와 “운영에서 버티는 구조”의 차이를 처음 체감했습니다.

---

## 진행 현황

| 구분 | 상태 |
| :--- | :--- |
| 01 리눅스·네트워크 기초 | 실습 진행 중 — 기본 명령어·권한·파일 시스템·사용자 관리 정리 완료 |
| 02 홈랩 설계 | 구성도 작성 예정 |
| 03 트러블슈팅 보고서 | 실습 중 발생한 4건 정리 완료, 계속 추가 |
| 04 AWS 클라우드 | SAA 로드맵에 맞춰 실습 예정 |
| 05 자동화 스크립트 | 점검·백업 스크립트 작성 예정 |

---

<sub>이 저장소의 모든 문서는 실제로 수행한 실습과 장애 대응을 바탕으로 작성합니다. 실행하지 않은 내용은 넣지 않습니다.</sub>
