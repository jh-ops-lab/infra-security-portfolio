# 04. 사용자 관리 — `useradd`·`userdel`·`passwd`, 계정·그룹 관련 파일

> **실습일** 2026-12-21 · **진도** 4강 (사용자 관리)
> **실습 환경** VMware Workstation Pro · Ubuntu Linux 최소 설치(Minimal) / 강의 시연은 CentOS
> **목표** 사용자 계정을 만들고·지우고·전환하면서, 그 결과가 `/etc/passwd`·`/etc/shadow`·`/etc/group`에 어떻게 기록되는지 확인한다.

## 1. 이번 실습에서 익힌 핵심 명령

| 명령 | 하는 일 | 주의할 점 |
| :--- | :--- | :--- |
| `useradd [옵션] 계정명` | 새 사용자 계정 생성 | Ubuntu에서는 `-m`을 줘야 `/home/계정명`이 생김 |
| `adduser 계정명` | 대화형으로 계정 생성 | Debian·Ubuntu 계열 전용, Minimal 이미지에는 미설치일 수 있음 |
| `passwd [계정명]` | 비밀번호 설정·변경 | 암호화된 해시는 `/etc/shadow`에 기록 |
| `userdel [-r] 계정명` | 사용자 삭제 | `-r` 없이 지우면 홈 디렉터리가 남음 |
| `su [-] 계정명` | 다른 사용자로 전환 | `-` 유무로 환경변수·작업 디렉터리가 달라짐 |
| `usermod [옵션] 계정명` | 생성된 계정의 정보 변경 | 홈 디렉터리·그룹·유효기간 등 |
| `chage [옵션] 계정명` | 계정 사용 기간(비밀번호 에이징) 변경 | `/etc/shadow`의 기간 필드를 다룸 |
| `groupadd` / `groupdel` / `groupmod` | 그룹 생성·삭제·설정 변경 | `/etc/group`·`/etc/gshadow`에 기록 |
| `id` / `groups` | 계정의 UID·GID·소속 그룹 확인 | 계정이 실제로 지워졌는지 확인할 때도 씀 |
| `users` / `who` / `w` | 현재 로그인한 사용자 확인 | 전체 계정 목록이 아니라 **접속 중인 사용자**만 보여줌 |

## 2. 사용자 생성·삭제·패스워드 지정

### 2.1 사용자 생성 — `useradd` / `adduser`

새 사용자를 만들 때 쓰는 명령은 `useradd` 또는 `adduser`입니다. 계정이 만들어지면 `/home` 아래에 **계정명과 같은 이름의 홈 디렉터리**가 생기고, `/etc/passwd`·`/etc/group`·`/etc/shadow`에 사용자 정보가 기록됩니다.

```
useradd [옵션] 계정명
adduser 계정명
```

강의(CentOS) 시연:

```
[root@localhost ~]# useradd test1
[root@localhost ~]# adduser test2
[root@localhost ~]# ls /home
centos  test1  test2
```

> **Ubuntu에서는 `useradd -m test1` (`--create-home`)을 써야 `/home/test1`이 생깁니다.**
> CentOS(RHEL 계열)는 `useradd test1`만으로 홈 디렉터리가 만들어지지만, Ubuntu·Debian은 기본값이 “홈 디렉터리 미생성”이라 `-m`을 빼먹으면 계정만 있고 홈은 없는 상태가 됩니다.
> Minimal 이미지에는 `adduser` 패키지가 기본 미설치일 수 있으므로, 없으면 `sudo apt install adduser`로 설치하거나 `useradd -m`을 씁니다.

### 2.2 패스워드 설정 — `passwd`

`useradd`로 계정을 만든 직후에는 비밀번호가 잠긴 상태(`/etc/shadow`에 `!!`)입니다. `passwd [계정명]`으로 비밀번호를 지정하면 지정된 비밀번호가 `/etc/shadow`에 암호화되어 기록됩니다. (`/etc/passwd`에는 기본 정보만 기록)

```
[root@localhost ~]# passwd test1
test1 사용자의 비밀 번호 변경 중
새  암호:
잘못된 암호: 암호는 8 개의 문자 보다 짧습니다
새  암호 재입력:
passwd: 모든 인증 토큰이 성공적으로 업데이트 되었습니다.
```

- `root`는 다른 계정의 비밀번호를 기존 암호 없이 바꿀 수 있습니다. 일반 사용자가 자기 비밀번호를 바꿀 때는 `passwd`만 입력합니다.
- 비밀번호는 **평문으로 저장되지 않습니다.** `/etc/shadow`의 2번 필드에 `$6$...` 같은 해시 문자열로 남습니다.

### 2.3 사용자 삭제 — `userdel`

사용자를 지울 때도 `/etc/passwd`·`/etc/group`·`/etc/shadow`의 계정 정보가 함께 지워집니다.

```
userdel [옵션] 계정명
userdel -r 계정명      # 홈 디렉터리와 메일 스풀까지 삭제
```

```
[root@localhost ~]# userdel test1
[root@localhost ~]# ls /home
centos  test1  test2          # 옵션 없이 지웠더니 test1 홈은 그대로 남음

[root@localhost ~]# userdel -r test2
[root@localhost ~]# ls /home
centos  test1                 # -r로 지운 test2 홈은 사라짐
```

| 구분 | `userdel 계정명` | `userdel -r 계정명` |
| :--- | :--- | :--- |
| 계정 정보(`/etc/passwd` 등) | 삭제 | 삭제 |
| 홈 디렉터리(`/home/계정명`) | **남음** | 삭제 |
| 메일 스풀(`/var/spool/mail/계정명`) | 남음 | 삭제 |

- 옵션 없이 지운 경우, 같은 이름으로 `useradd test1`을 다시 실행하면 `홈 디렉터리가 이미 있습니다` 경고와 함께 기존 디렉터리를 재사용하는 상황이 생깁니다.
- 홈 디렉터리가 애초에 없는 계정에 `userdel -r`을 실행하면 `home directory ... not found` · `mail spool ... not found` 경고가 뜨지만, **계정 삭제 자체는 정상 완료**됩니다. `id <계정명>`으로 확인하면 `no such user`가 나옵니다.

### 2.4 여러 계정 한 번에 지우기

```
# 앞의 명령이 성공했을 때만 다음을 실행
userdel -r test1 && userdel -r test2

# 목록을 돌면서 한 번에 삭제
for u in test1 test2; do userdel -r $u; done
```

## 3. 사용자 정보 확인 — `cat ... | grep`

계정을 만들면 세 파일에 같은 사용자 정보가 나뉘어 기록됩니다.

```
[root@localhost ~]# cat /etc/passwd | grep test2
test2:x:1004:1004::/home/test2:/bin/bash

[root@localhost ~]# cat /etc/shadow | grep test2
test2:!!:18845:0:99999:7:::                 # 비밀번호 설정 전
test2:$6$889NpPleo7...:18845:0:99999:7:::   # passwd 설정 후(해시)

[root@localhost ~]# cat /etc/group | grep test2
test2:x:1004:
```

- `/etc/passwd` — 사용자 기본 정보, 로그인 시 참조
- `/etc/shadow` — 암호화된 패스워드와 계정 유효기간 (`root`만 읽기 가능)
- `/etc/group` — 그룹 정보와 구성원 목록

> **전체 사용자 목록은 `ls /home`이 아니라 `/etc/passwd`에서 봅니다.**
> `ls /home`은 홈 디렉터리가 있는 계정만 보여 주고, 시스템 계정·홈 없는 계정은 빠집니다.

```
$ cat /etc/passwd                     # 전체 계정
$ cut -d: -f1 /etc/passwd             # 사용자명만 (-d 구분자 :, -f 1번 필드)
$ grep /bin/bash /etc/passwd          # 로그인 셸이 bash인 계정만
```

## 4. 사용자 전환 — `su`와 `su -`

현재 사용자에서 다른 사용자나 관리자(`root`)로 **로그아웃 없이** 전환하는 명령입니다.

```
su [옵션] 계정명
su 계정명         # 현재 환경·작업 디렉터리를 그대로 둔 채 사용자만 바꿈
su - 계정명       # 로그인 셸로 새로 시작 (환경변수·홈 디렉터리까지 전환)
```

```
[root@localhost ~]# su centos
[centos@localhost root]$ cd
[centos@localhost ~]$ su root
암호:
[root@localhost centos]#

[root@localhost ~]# su - centos
[centos@localhost ~]$ su - root
암호:
[root@localhost ~]#
```

| 구분 | `su 계정명` | `su - 계정명` |
| :--- | :--- | :--- |
| 셸 | 현재 셸·환경변수 유지 | 로그인 셸로 새로 시작(`/etc/profile`, `~/.bashrc` 적용) |
| 작업 디렉터리 | 그대로 | 전환한 사용자의 홈 디렉터리로 이동 |
| 프롬프트 | `[centos@localhost root]$` (root의 위치 유지) | `[centos@localhost ~]$` (centos의 홈) |

- `root → 일반 사용자` 전환은 인증이 필요 없고, `일반 사용자 → root` 전환은 root 암호가 필요합니다.
- 전환 후 원래 사용자로 돌아가려면 `exit`를 입력합니다.

## 5. 사용자 관련 파일

### 5.1 `/etc/passwd` — 7개 필드

`root : x : 0 : 0 : root : /root : /bin/bash`

| # | 필드 | 의미 | 예 |
| :--- | :--- | :--- | :--- |
| ① | 사용자명 | 로그인 계정명 | `root`, `test2` |
| ② | 패스워드 위치 | `x`면 `/etc/shadow`에 암호화되어 저장 | `x` |
| ③ | UID | 사용자 번호 (`root`=0) | `0`, `1004` |
| ④ | GID | 기본 그룹 번호 | `0`, `1004` |
| ⑤ | 사용자 이름(설명) | GECOS 필드, 부가 설명 | `root`, 빈 값 |
| ⑥ | 홈 디렉터리 | 로그인 직후 위치 | `/root`, `/home/test2` |
| ⑦ | 로그인 셸 | 로그인 시 실행할 셸 | `/bin/bash`, `/sbin/nologin` |

### 5.2 `/etc/shadow` — 9개 필드

`root: asdfasdf... : : :0:99999:7: : :`

| # | 필드 | 의미 | 기본값 |
| :--- | :--- | :--- | :--- |
| ① | 사용자명 | 로그인 계정명 | — |
| ② | 패스워드 | 암호화된 해시 (`!!`면 비밀번호 미설정·잠김) | — |
| ③ | 패스워드 수정일 | 마지막 변경일 (1970-01-01 이후 일수) | 공백 가능 |
| ④ | 패스워드 변경 최소일 | 이 일수 전에는 바꿀 수 없음 | `0` |
| ⑤ | 패스워드 변경 최대일 | 이 일수가 지나면 변경 요구 | `99999` |
| ⑥ | 패스워드 만료 경고일 | 만료 며칠 전부터 경고할지 | `7` |
| ⑦ | 비활성 유예일 | 만료 후 며칠 뒤 계정을 비활성화할지 | 공백 가능 |
| ⑧ | 계정 만료일 | 계정 자체의 만료일 | 공백 가능 |
| ⑨ | 예약 필드 | 추후 사용 예정 | 공백 가능 |

> ③④⑧⑨번은 설정하지 않으면 공백으로 두며, 값이 있을 때만 표시됩니다.

### 5.3 `/etc/default/useradd` — `useradd` 기본값

사용자 계정을 만들 때 `useradd`가 이 파일에 기록된 기본값을 읽어 계정을 생성합니다. 파일을 직접 편집하거나 `useradd -D` 옵션으로 확인·변경할 수 있습니다.

### 5.4 `/etc/login.defs` — 계정 설정 기본값

사용자 계정 설정에 관한 기본값이 정의된 파일로, 계정 생성 시 반드시 참조합니다.

| 항목 | 기본값 | 의미 |
| :--- | :--- | :--- |
| `PASS_MAX_DAYS` | `99999` | 비밀번호 최대 사용 일수 |
| `PASS_MIN_DAYS` | `0` | 비밀번호 최소 사용 일수 |
| `PASS_MIN_LEN` | `5` | 비밀번호 최소 길이 |
| `PASS_WARN_AGE` | `7` | 만료 전 경고 일수 |

### 5.5 `/etc/group` — 그룹 정보 (4개 필드)

`test2 : x : 1004 : ` → `그룹명 : 그룹 패스워드(x) : GID : 구성원`

| 필드 | 의미 |
| :--- | :--- |
| ① 그룹명 | 그룹 이름 |
| ② 패스워드 | `x`면 그룹 암호는 `/etc/gshadow`에 저장 |
| ③ GID | 그룹 번호 |
| ④ 구성원 | 그룹에 속한 사용자 목록(쉼표로 구분) |

## 6. 사용자 계정 관리 — `usermod`, `chage`

### 6.1 `usermod` — 생성된 계정 정보 변경

```
usermod [옵션] 계정명
```

홈 디렉터리, 그룹, 유효기간 등 이미 만든 계정의 정보를 바꿉니다. 자주 쓰는 옵션은 다음과 같습니다.

| 옵션 | 하는 일 |
| :--- | :--- |
| `-d 홈디렉터리` | 홈 디렉터리 경로 변경 |
| `-g 그룹` | 기본(primary) 그룹 변경 |
| `-G 그룹` | 보조 그룹 지정 (`-aG`로 기존 그룹에 추가) |
| `-s 셸` | 로그인 셸 변경 |
| `-l 새이름` | 계정명 변경 |
| `-L` / `-U` | 계정 잠금 / 잠금 해제 |
| `-e YYYY-MM-DD` | 계정 만료일 설정 |

### 6.2 `chage` — 계정 사용 기간(비밀번호 에이징) 변경

```
chage [옵션] 계정명
chage -l 계정명     # 현재 설정 확인
```

생성된 사용자의 계정 사용기간에 대한 정보를 변경합니다. `/etc/shadow`의 ③~⑧번 필드를 다루는 명령입니다.

| 옵션 | 하는 일 |
| :--- | :--- |
| `-l` | 현재 에이징 설정 출력 |
| `-m 일수` | 비밀번호 변경 최소일 |
| `-M 일수` | 비밀번호 변경 최대일 |
| `-W 일수` | 만료 경고일 |
| `-I 일수` | 비활성 유예일 |
| `-E 날짜` | 계정 만료일 (`YYYY-MM-DD`) |

## 7. 그룹 관리 — `/etc/group`, `/etc/gshadow`

| 파일·명령 | 역할 |
| :--- | :--- |
| `/etc/group` | 그룹 정보 저장 (그룹명·패스워드·GID·구성원) |
| `/etc/gshadow` | 그룹 암호와 그룹 관리자·구성원 정보 저장 (`root`만 읽기 가능) |
| `groupadd [옵션] 그룹명` | 새 그룹 생성 |
| `groupdel 그룹명` | 그룹 삭제 |
| `groupmod [옵션] 그룹명` | 그룹 설정 변경 (`-n` 이름 변경, `-g` GID 변경) |
| `gpasswd [옵션] 그룹명` | 그룹 비밀번호·구성원 관리 |

> 강의 슬라이드에 `/etc/groupadd`, `/etc/gsshadow`로 적힌 부분이 있는데, 정확한 것은 명령어 `groupadd`·`groupdel`·`groupmod`와 파일 `/etc/gshadow`입니다. `/etc` 아래에 있는 것은 파일뿐입니다.

## 8. 사용자 조회 관련 명령어

| 명령 | 출력 내용 |
| :--- | :--- |
| `users` | 시스템에 로그인한 사용자 이름만 간단히 출력 |
| `who` | 로그인한 사용자(계정명, 터미널, 접속 시간, 접속 서버 정보) |
| `w` | 현재 접속 중인 사용자의 작업 내용까지 요약 |
| `id [계정명]` | 계정의 UID·GID·소속 그룹 |
| `groups [계정명]` | 계정이 속한 그룹 목록 |

```
$ id test2
uid=1004(test2) gid=1004(test2) groups=1004(test2)

$ id test1
id: 'test1': no such user          # 삭제 확인
```

`users`·`who`·`w`는 **지금 로그인해 있는 사용자**를 보여 줄 뿐이라, 전체 계정 목록을 볼 때는 쓰지 않습니다. 전체 계정은 `/etc/passwd`에서 확인합니다.

## 9. 오늘 실습에서 겪은 환경 차이 (Ubuntu Minimal)

| 상황 | 내용 | 대응 |
| :--- | :--- | :--- |
| `useradd test1` 후 `/home/test1`이 없음 | Ubuntu는 기본값이 홈 디렉터리 미생성 | `useradd -m test1` (`--create-home`) |
| `adduser` 명령이 없음 | Minimal 이미지에는 패키지가 빠져 있을 수 있음 | `sudo apt install adduser` 또는 `useradd -m` 사용 |
| `userdel -r` 시 `home directory ... not found` · `mail spool ... not found` 경고 | 홈·메일 스풀이 없는 계정이라 나는 경고 | 계정 삭제는 정상 완료 — `id <계정명>`으로 확인 |
| 계정 전체 목록이 궁금 | `ls /home`은 홈이 있는 계정만 보여 줌 | `cat /etc/passwd`, `cut -d: -f1 /etc/passwd`, `grep /bin/bash /etc/passwd` |

## 10. 배운 점

- **계정의 실체는 `/etc/passwd`에 있다.** 홈 디렉터리(`ls /home`)와 계정 정보(`/etc/passwd`)는 다른 것이고, 계정이 지워졌는지는 `id`로 확인한다.
- **같은 명령도 배포판 기본값에 따라 결과가 달라진다.** CentOS의 `useradd`와 Ubuntu의 `useradd`는 홈 디렉터리를 만드는 기본값이 다르다.
- **`userdel`은 이름만 지우고 `-r`은 집까지 지운다.** 옵션을 빼면 `/home`에 옛 홈이 남아, 같은 이름을 다시 만들 때 그 디렉터리를 재사용한다.
- **`su`와 `su -`는 다른 전환이다.** `-`가 없으면 환경과 작업 위치가 이전 사용자에 그대로 남는다.

## 참고

- `man useradd`, `man userdel`, `man usermod`, `man chage`, `man shadow`
- 관련 문서: [02. 기본 명령어와 권한](./02-linux-basic-commands-permissions.md) · [03. 파일 시스템과 inode·링크](./03-filesystem-fhs-inode-links.md)

## 다음 단계

- 5강 학습 노트 추가 시 이 목차에 이어서 기록
