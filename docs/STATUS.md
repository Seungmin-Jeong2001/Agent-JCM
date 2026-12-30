# Agent-JCM 개발 현황

2026년 12월 30일 기준 · 1주 차 · **F01 완료 · F02 진행 중**

[프로젝트 개요](../README.md) · [설치 절차](F01.md) · [전체 일정](ROADMAP.md) · [검증 및 장애 기록](WORKLOG.md)

맥북에서 `ssh jcm`으로 삼성 서버에 접속했다. 기존에는 재부팅 후 공유기가 할당한 IP를 본체에서 확인해야 했다. 지금은 맥의 SSH 별칭에 Tailscale 기기 이름과 관리자 계정을 지정해 같은 명령으로 접속한다.

| 확인 단계 | 확인한 근거 | 결과 |
| --- | --- | --- |
| 설치와 부팅 | `hostnamectl`, `lsblk`, `df` | Ubuntu Server 24.04.5 LTS, 내장 SSD 부팅, 루트 여유 공간 약 209GiB |
| 저장장치 | SMART 종합 판정과 짧은 자체 검사 이력 | 첫 검사는 재부팅으로 중단, 재검사는 오류 없이 완료 |
| 네트워크 | 부팅 저널의 SSH 소켓과 DHCP 기록 | 본체 로그인 전 SSH 수신 대기와 Wi-Fi 주소 할당 확인 |
| 원격 관리 | 서버의 `tailscale status`와 맥에서의 접속 시험 | Tailscale IPv4, MagicDNS, `ssh jcm` 모두 접속 성공 |
| 인증 설정 | 맥의 `ssh -G jcm`과 키 파일 권한 | 전용 키 지정 확인. 공개 키만 사용하는 새 연결은 검증 전 |

[작업 기록](WORKLOG.md)에는 장애별 조치와 재검사 결과를, [F02](F02.md)에는 다음 검증에 사용할 명령과 예상 결과를 정리했다.

## 1. 구성 요소별 진행 상황

| 담당 | 확인한 결과 | 다음 검증 |
| --- | --- | --- |
| 장군 · 서버 | Ubuntu 설치, SSD 검사 통과, 덮개를 닫은 뒤 작업 지속, 맥에서 Tailscale IP와 MagicDNS 이름으로 SSH 접속 | 공개 키 전용 접속, 접근 정책 |
| 쿠키 · 저장소 | Markdown 저장 도구(`tools/save_note.py`)를 맥에서 시험했다. WebDAV 서비스 파일(`deploy/jcm-webdav.service`)을 작성했다. | 서버 배포, 시험 Vault 동기화, 별도 장치 백업과 복구 |
| 몽이 · 일정 | [일정 배정과 알림 규칙](DESIGN.md)을 설계했다. | Python·SQLite 구현, Google Calendar·Gmail 연동, 재시작과 중복 발송 시험 |

기존 iCloud Vault는 아직 이전하지 않았다. 시험용 `JCM-Test`에서 충돌·삭제·복구를 확인하고 원본을 별도 장치에 백업한 뒤 실제 자료를 옮긴다. 이전 검증이 끝날 때까지 iCloud 원본을 보존한다.

## 2. 현재 장비와 설치 결과

| 항목 | 확인 내용 |
| --- | --- |
| 개발·관리 | MacBook Air M1 16GB |
| 운영 서버 | Samsung NT371B5J · Intel Core i3-4100M · RAM 8GB |
| 운영체제 | Ubuntu Server 24.04.5 LTS · x86-64 · 설치 직후 커널 `6.8.0-163-generic` |
| 로그인 | 본체에서 관리자 계정으로 로그인 확인. `jcm`은 향후 서비스 전용 계정으로 예약 |
| 저장장치 | Samsung SSD 750 EVO 250GB · LVM 없이 `/dev/sda1`에 `/boot/efi`, `/dev/sda2`에 `/` 마운트 |
| 설치 직후 자원 | 루트 파일 시스템 228GiB 중 약 209GiB 사용 가능 · 인식된 메모리 7.7GiB · 스왑 4GiB |
| 네트워크 | 재부팅 후 Qualcomm Atheros QCA6174(`wlp1s0`)가 UP이고 IPv4 주소를 받았다. 이전 세션과 주소가 달라졌다. |

## 3. 원격 접속 운영 방향

**맥북에서 Tailscale을 통해 삼성 서버의 OpenSSH에 접속한다.** 초기 설정에 사용한 집 안 LAN 연결은 키 인증을 검증할 때까지 유지한다.

| 단계 | 접속 경로 | 전환 기준 |
| --- | --- | --- |
| F01 · 초기 확인 | 맥북 → 서버의 LAN 주소 → OpenSSH | Ubuntu 설치, SSD 상태, Wi-Fi와 SSH 접속 확인 |
| F02 · 상시 관리 | 맥북 → Tailscale 사설망 → 서버의 OpenSSH | 서버 이름과 관리 키로 접속, 접근 제한 확인 |
| F03 · 노트 동기화 | 허용한 Obsidian 기기 → Tailscale Serve의 HTTPS 주소 → 서버 내부 WebDAV | 인증 없는 요청은 401, 정상 인증은 207. 재부팅 후에도 동일하게 동작 |
| F10 · 문서 저장 | 맥북 Codex → Tailscale → 전용 SSH 별칭 `jcm-note` | 전용 키로 고정 명령만 실행하고 `00-Inbox/GPT/` 안에 새 문서만 생성 |

Tailscale은 기기 사이의 사설 연결을 제공하고 OpenSSH는 서버의 터미널 로그인을 처리한다. F02에서는 일반 OpenSSH를 유지하는 안을 우선한다. 이렇게 하면 F10에서 전용 키에 명령을 제한하는 [기존 저장 방식](SETUP.md)을 그대로 시험할 수 있다. 별도 기능인 [Tailscale SSH](https://tailscale.com/docs/features/tailscale-ssh)를 켜면 Tailscale 주소로 들어오는 22번 연결을 Tailscale이 직접 처리하므로 해당 키 제한을 다시 검토해야 한다.

전환 중에는 본체 콘솔을 사용할 수 있게 두고 기존 세션을 유지한다. 별도 세션에서 Tailscale을 통한 키 로그인을 검증한 뒤 일반 LAN의 직접 SSH와 비밀번호 인증을 제한한다. 공유기에서 외부로 22번 포트를 열지 않는다. 무인 운영 시 본체는 로그아웃해 키보드 오입력으로 관리자 명령이 실행되는 것을 예방한다.

## 4. 개발 이력과 남은 문제

| 항목 | 결과 및 후속 작업 |
| --- | --- |
| 프로젝트 이전 | 12월 29일 백업 원본 8개를 복원하고 ZIP과 바이트 단위로 대조했다. 로컬 Git에 `main`과 `docs/f01-server-check`를 구성했다. GitHub 저장소는 [Agent-JCM](https://github.com/Seungmin-Jeong2001/Agent-JCM)이다. 로컬 Git의 원격 주소 등록은 남아 있다. |
| 설치 USB | 최초 기록 중단 후 ISO 원본은 정상이었고 USB와의 대조는 실패했다. SanDisk를 초기화한 뒤 설치기 진입과 SSD 부팅을 확인했다. 재기록 직후의 검증 결과는 별도로 받지 못했다. [제작 원리](ETCHER.md) · [검사 과정](F01.md) |
| 문서 중복 | 맥에서 동일 요청 8개를 동시에 보내 1건 생성, 7건 중복 방지를 확인했다. 기존 문서를 옮긴 뒤 재요청하면 다시 생성되는 문제가 남았다. F12에서 요청 ID와 처리 이력 도입을 검토한다. |
| 원격 확인 | 맥에서 Tailscale 주소로 접속 성공. 핫스팟 외부망 시험, 덮개를 닫은 채 재부팅 후 무인 접속 시험, Windows PC 등록은 요청에 따라 이번 범위에서 제외했다. |

## 5. 다음 작업 순서

1. **F02 인증 검증 · 12월 31일까지 목표** — 맥의 새 터미널에서 공개 키만 허용한 SSH 접속을 시험하고 서버의 `tailscaled` 자동 시작 설정과 현재 상태를 확인한다.
2. **F02 접근 제한 · 1월 1~2일 목표** — [F02 구축 계획](F02.md)에 따라 맥북 전용 관리자 키로 새 연결을 확인한 뒤 [접근 정책](https://tailscale.com/docs/features/access-control)과 LAN 직접 접속 제한을 점검한다.
3. **F03 · 1월 3~4일 목표** — rclone을 루프백에만 연결하고 인증을 검증한 뒤 [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve)로 시험용 WebDAV를 제공한다.

이후 목표는 1월 18일 개인 저장소, 1월 25일 GPT 문서 저장, 2월 8일 일정 비서다. 주 8시간씩 6주를 계획했다. 동기화나 복구 시험이 실패하면 실제 자료 이전을 미루고 [일정표](ROADMAP.md)를 조정한다. 기술 블로그와 로컬 LLM은 이후 확장 과제로 둔다.
