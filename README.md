# Agent-JCM

**장군은 서버를 지키고, 쿠키는 노트를 배달하고, 몽이는 하루 일정을 챙긴다.**

Agent-JCM은 유휴 노트북을 Obsidian 홈서버로 바꾸는 개인 프로젝트다. iCloud에 있던 노트와 첨부 파일을 직접 관리하고, Codex에 요청한 문서와 매일의 일정표를 같은 Vault에서 열어 보는 것이 목표다.

| 담당 | 하는 일 | 진행 상황 |
| --- | --- | --- |
| **Janggun** · 장군 | Ubuntu Server, Tailscale, WebDAV로 개인 저장소 운영 | F01 본체 로그인 성공, SSH와 덮개 동작 확인 예정 |
| **Cookie** · 쿠키 | Codex에서 받은 Markdown을 Obsidian에 저장 | 저장 도구 로컬 검증, 기기 간 동기화 시험 예정 |
| **Mongi** · 몽이 | 빈 시간에 할 일을 배정하고 Gmail과 일지로 안내 | 일정 계산과 알림 설계 |

## 현재 작업 · F01

[개발 현황 · 2026-12-30](docs/STATUS.md)에서 설치 결과와 남은 작업을 확인할 수 있다. 삼성 노트북에서 Ubuntu 부팅과 로컬 로그인, Wi-Fi 주소 할당을 확인했다. 다음 작업은 [첫 SSH 접속과 덮개 동작 확인](docs/F01.md)이다. 집 안 IP로 직접 접속하는 방식은 초기 점검에만 사용하고 F02부터 Tailscale을 기본 접속 경로로 전환할 계획이다.

## 문서 안내

| 목적 | 문서 |
| --- | --- |
| 지금까지 확인한 결과와 다음 작업 | [개발 현황](docs/STATUS.md) · [작업 및 장애 기록](docs/WORKLOG.md) |
| 서버 구성과 데이터 흐름 이해 | [시스템 설계](docs/DESIGN.md) |
| 맥에서 설치 USB 제작과 삼성 노트북 설정 | [Etcher 선택 이유](docs/ETCHER.md) · [F01 설치와 원격 접속](docs/F01.md) |
| Tailscale, WebDAV와 iCloud 이전 준비 | [구축 및 이전 절차](docs/SETUP.md) |
| 개발 계획과 변경 관리 | [F01~F18 일정](docs/ROADMAP.md) · [Git 운영 규칙](CONTRIBUTING.md) |

이번 공개 범위는 한국어 개발 문서다. 설치 예시에 나오는 `tools/`와 `deploy/` 파일은 로컬 프로젝트에 있다. 실제 Vault, 백업, 접속 정보는 공개하지 않는다.

## 구축 목표

| 순서 | 목표 | 완료 기준 |
| --- | --- | --- |
| 1 | Ubuntu Server 상시 운영 | 전원을 연결하고 덮개를 닫아도 Tailscale로 접속된다. 재부팅 후 로그인 없이 서비스가 실행된다. |
| 2 | iCloud에서 개인 Vault로 이전 | 사용하는 모든 기기에서 노트와 첨부 파일이 양방향으로 동기화되고 백업에서 복구된다. |
| 3 | GPT 문서 저장 | Codex에 글 작성을 요청하면 서버의 `00-Inbox/GPT/`에 새 Markdown 파일이 생긴다. 다른 기기에서도 동기화 후 확인한다. |
| 4 | 일정 정리 | 맥북을 꺼 둬도 하루 계획을 Obsidian과 Gmail에서 확인한다. 확정 일정은 Google Calendar에 기록한다. |

## 개발 환경

삼성 NT371B5J(i3-4100M, RAM 8GB, Samsung SSD 750 EVO 250GB)를 서버로 사용하고 MacBook Air M1에서 개발한다. GitHub 저장소 이름은 `Agent-JCM`, 기존 로컬 프로젝트 폴더는 `Agent_JCM`이다. JCM은 Janggun, Cookie, Mongi의 첫 글자다.

## 로컬 저장 도구 검증 예시

로컬 프로젝트에 `tools/save_note.py`가 있을 때만 실행한다. Python 3.10 이상이 설치된 macOS 또는 Linux에서 프로젝트 루트를 연다. 임시 폴더에 한글 Markdown 파일 한 개를 만든다.

```bash
inbox="$(mktemp -d)"
inbox="$(realpath "$inbox")"
python3 tools/save_note.py --inbox "$inbox" <<'JSON'
{"title":"쿠키의 첫 배달","markdown":"# 쿠키의 첫 배달\n\n장군이 지키는 서버에 노트 한 장이 도착했다.\n"}
JSON
cat "$inbox/쿠키의 첫 배달.md"
```

같은 폴더에 같은 요청을 반복하면 `already_saved`, 같은 제목으로 다른 내용을 보내면 `name_conflict`가 반환된다.

## 구축 후 사용 예시

기기마다 처음 한 번 Tailscale을 연결하고 Obsidian의 로컬 Vault에 Remotely Save를 설정한다. 앱을 열어 최신 변경을 받은 뒤 편집하고, 다른 기기로 넘어가기 전에 동기화가 끝났는지 확인한다. 인터넷이 끊겨도 기기에 저장된 노트를 편집할 수 있다.

예를 들어 맥북의 Codex에서 “오늘 정리한 Calico 네트워크 문제를 원인·조치·검증 순서로 작성해 JCM에 저장해 줘”라고 요청한다. 저장 도구가 성공을 반환하면 휴대폰에서 동기화해 열어 본다. 일반 ChatGPT 대화에서 작성한 내용은 저장 가능한 Codex 작업으로 전달한다.
