# Agent-JCM · 시스템 설계

[개요](../README.md) · [설치와 이전](SETUP.md) · [개발 일정](ROADMAP.md)

## 1. Linux 서버와 Obsidian

삼성 NT371B5J(i3-4100M, RAM 8GB, Samsung SSD 750 EVO 250GB)에 Ubuntu Server 24.04.5 LTS를 설치했다. 우선순위는 데이터 보존, 재부팅 후 자동 복구, 기기 간 동기화 순이다. 1차 구축은 systemd와 일반 파일로 운영한다.

```mermaid
flowchart TD
    PC["Mac · Windows의 로컬 Vault"] <-->|"Remotely Save"| Serve["Tailscale Serve · HTTPS"]
    Phone["iOS · Android의 로컬 Vault"] <-->|"Remotely Save"| Serve
    GPT["맥북 Codex"] -->|"전용 SSH 키 · Tailscale"| Writer["Markdown 생성 명령"]
    subgraph Samsung["삼성 Ubuntu 서버"]
        Serve <--> DAV["WebDAV · rclone"]
        DAV <--> Vault["JCM Vault"]
        Writer -->|"00-Inbox/GPT"| Vault
        Job["일정 비서"] -->|"Daily"| Vault
    end
    Vault -->|"버전별 복사"| Backup["별도 장치 백업"]
    Job <--> Cal["Google Calendar"]
    Job --> Mail["Gmail"]
```

| 데이터 | 보관 위치와 변경 규칙 |
| --- | --- |
| 노트와 첨부 | 서버의 `/srv/jcm/dav/JCM/`와 각 기기의 로컬 복제본을 동기화한다. 기존 링크 유지를 위해 처음에는 원래 폴더 구조를 보존한다. |
| 편집 환경 | 테마·플러그인·인증 설정은 각 기기에 둔다. 숨김 파일과 밑줄로 시작하는 폴더의 처리 범위를 이전 전에 확인한다. |
| GPT 결과 | 서버의 `00-Inbox/GPT/`에 새 문서만 만든다. 사용자가 확인한 후 원하는 위치로 옮긴다. |
| 일정 결과 | 서버가 `Daily/YYYY-MM-DD.md`의 자동 영역을 관리한다. 작업 원본은 별도 SQLite에 보관한다. |
| 인증과 상태 | SSH 키, WebDAV 비밀번호 파일, OAuth 토큰, SQLite, 로그와 백업은 WebDAV 루트 밖에 둔다. |
| 공개 글 | 개인 Vault와 분리한 블로그 저장소에 검토한 글과 공개용 첨부만 복사한다. 블로그는 후속 과제다. |

### 서버 관리 경로

초기 점검에서는 집 네트워크의 IP로 SSH에 접속한다. F02부터 맥북과 Windows PC는 집 안팎에서 모두 Tailscale을 통해 서버에 접속하도록 구성한다. 터미널 로그인에는 일반 OpenSSH를 사용하고 관리 키와 문서 저장 전용 키의 권한을 분리한다. [개발 현황 3절](STATUS.md)에 전환 순서와 검증 기준을 정리했다.

### 기기별 동기화

개인 계정은 Obsidian 로그인, Tailscale 기기 인증, WebDAV 접근으로 나뉜다. 새 기기는 각각 등록한다. Tailscale Serve의 HTTPS 주소를 통해 서버에 접속하며 개인 기기에만 접근을 허용한다. WebDAV에는 별도 인증을 적용한다.

- Mac, Windows, iPhone, iPad, Android에서 동일한 이름의 로컬 Vault와 동일한 WebDAV 대상을 사용한다. iOS는 커뮤니티 플러그인의 실제 동작을 먼저 확인한다.
- 앱을 열었을 때와 저장 후 동기화를 사용한다. 휴대폰 백그라운드에서는 즉시 반영을 기대하기 어렵다. 파일이 없으면 수동 동기화 결과와 마지막 오류를 확인한다.
- 기기가 오프라인일 때 같은 문서를 두 곳에서 수정하면 충돌할 수 있다. 무료판의 충돌 선택은 내용 병합을 보장하지 않는다. 서로 다른 수정본이 있으면 각 기기에서 별도로 복사한 뒤 수동 병합한다.
- 서버에서 직접 읽고 쓸 수 있도록 Remotely Save의 파일 암호화 기능은 끈다. 실제 서버에는 평문 파일이 저장된다. 전송은 Tailscale과 HTTPS로 보호한다. 별도 매체에 버전별 백업을 보관한다.

## 2. GPT 요청을 Markdown으로 저장

현재 기본 경로는 맥북의 Codex가 문서를 작성해 OpenSSH로 삼성 서버의 저장 도구(`tools/save_note.py`)를 호출하는 방식이다. 맥북은 요청을 전달할 때만 켜져 있으면 된다. 별도 모델 API 키 없이 사용할 수 있으며 Codex의 계정 사용 한도가 적용된다.

1. 사용자가 저장을 요청하면 문서 제목과 Markdown 본문을 JSON으로 구성한다. 비밀번호나 파일 경로는 입력값에 넣지 않는다.
2. 전용 SSH 키에 지정한 고정 명령이 서버에서 실행된다. 전달된 제목은 파일명 한 개로만 사용한다. UTF-8 JSON 기준 2 MiB까지 허용한다.
3. 새 문서는 `created`, 동일 제목·동일 본문 재시도는 `already_saved`를 반환한다. 이름이 겹치고 본문이 다르면 `name_conflict`로 중단한다. 동시 작성 시 완성된 파일만 게시한다.
4. 서버 응답에 파일명과 바이트 수가 있어야 저장 완료로 표시한다. 전송이 끊기면 같은 제목과 본문으로 다시 요청한다. 다른 기기 반영은 해당 기기의 동기화 후 확인한다.

**현재 중복 검사 범위** · 저장 도구는 지정한 Inbox 안의 현재 파일과 비교한다. 문서를 옮기거나 이름을 바꾼 후 같은 요청을 보내면 다시 생성될 수 있다. 응답이 불확실하면 이동 전에 결과를 먼저 확인한다. F12에서 재시도 식별자와 Vault 밖의 처리 기록을 검토한다.

일반 ChatGPT 웹·모바일 대화는 개인 Tailscale에 자동으로 연결되지 않는다. 이 경로가 필요하면 작성한 Markdown을 승인된 기기의 Codex로 전달한다. 추가 클라우드 중계는 기본 구성에서 제외한다.

## 3. 일정 비서

파이썬으로 시간표를 계산하고 정해진 양식으로 메일과 일지를 만든다. Gmail과 Calendar는 무료 할당량 내에서 사용한다. 기존 Plus 구독료와 전기료 외에 모델 호출료를 추가하지 않는 구성이다.

### 하루 계획 만들기

기본값은 한국 시간, 작업 가능 시간 09시~18시, 점심 12시~13시, 15분 단위다. 사용자가 설정에서 변경할 수 있게 한다. 메일 시간도 설정값으로 둔다.

1. 제목, 예상 소요 시간, 마감 일시, 우선순위를 입력한다. 소요 시간은 양수여야 하며 계산 시 15분 단위로 올림한다.
2. 오늘 남은 작업 시간에서 점심, 이미 확정한 일정, 바쁨으로 표시된 약속을 뺀다. 종일·반복 일정과 시간대 차이를 반영한다.
3. 마감이 가까운 일부터 배정하고, 마감이 같으면 우선순위와 등록 순서를 따른다. 마감이 없는 일은 마지막에 둔다.
4. 마감 전에 끝낼 수 있는 첫 연속 구간을 제안한다. 들어갈 자리가 없으면 미배정 사유를, 기한이 지났으면 기한 초과를 표시한다.
5. 수락 직전에 빈 시간을 다시 확인한다. 충돌하면 대체 시간을 제안한다. 한 번 수락한 제안에 같은 요청이 반복되면 기존 확정 결과를 보여 준다.

**검증 예시** · 오전 9시에 계획을 계산한다. 10시~11시에 면접이 있고 12시부터 점심이다. 오후 3시 마감인 90분짜리 지원서 검토는 13시~14시 30분에 들어간다. 수락 전에 14시에 약속이 생기면 남은 연속 시간이 부족하므로 미배정으로 표시한다.

### 화면과 알림

| 기능 | 입력 또는 실행 시점 | 확인할 결과 |
| --- | --- | --- |
| 오늘 화면 | 휴대폰 또는 PC로 접속 | 확정 일정, 제안, 미배정 작업, 마지막 동기화 시각, 발송 상태 |
| 할 일 관리 | 추가·수정·완료·미루기 | 완료 항목은 다음 계획에서 제외한다. 미룬 일은 새 시작 가능일을 지킨다. |
| 아침 브리핑 | 매일 09시 | 오늘의 약속, 추천 시간, 마감 경고, 오늘 화면 링크를 메일 한 통으로 보낸다. |
| 일정 알림 | 확정 일정 30분 전 | Google Calendar의 일정별 알림을 사용한다. 맥북이 잠든 상태에서도 휴대폰 수신을 시험한다. |
| 저녁 정리 | 매일 21시 | 완료 건수와 남은 일, 다음 날 마감을 보낸다. 빈 보고서는 생략한다. |

### 저장과 장애 처리

| 저장 항목 | 필요한 필드와 제약 |
| --- | --- |
| 할 일 | ID, 제목, 시작 가능일, 마감, 예상 분, 우선순위, 완료 시각 |
| 계획 | 제안 ID, 할 일 ID, 시작·종료, 상태, 캘린더 이벤트 ID. 한 할 일의 유효한 확정 일정은 최대 한 건이다. |
| 발송 기록 | 한국 날짜와 브리핑 종류를 묶어 고유키로 쓴다. 상태, 시도 횟수, 마지막 시각과 오류 유형을 저장한다. |

- **실행 환경** — Ubuntu Server 24.04 LTS에서 systemd가 전용 계정으로 단일 Python 프로세스를 실행한다. 로그인 없이 부팅 시 시작하고 APScheduler가 예약 작업을 수행한다. 시작 및 주기 점검 때 SQLite 기록과 현재 시각을 대조한다.
- **잠자기와 재시작** — 아침 메일은 정오 전까지, 저녁 메일은 당일 자정 전까지 누락분을 보충한다. 시간이 지나면 건너뛴 기록을 남긴다. 이미 등록된 일정 알림은 캘린더가 담당한다.
- **통신 실패** — 캘린더 조회 실패 시 새 시간 배정을 멈추고 마지막 동기화 시각을 표시한다. 등록 응답이 끊기면 제안별 고정 이벤트 ID로 조회한 뒤 결과를 복구한다.
- **메일 중복 방지** — 발송 전에 고유키를 먼저 확보한다. 일시적 거절이 명확하면 1분, 5분, 15분 뒤까지 유효 시간 안에서 재시도한다. 수락 여부가 불명확한 타임아웃이나 발송 중 중단은 확인 대기로 두고 본인이 수신 여부를 확인한 뒤 재발송한다.

### 접속과 Google 연동

- FastAPI는 삼성 서버의 루프백 주소에서 실행한다. WebDAV와 구분되는 별도 HTTPS 포트에 Tailscale Serve를 연결하고 본인 기기에서만 접근하도록 설정한다. 외부 모바일망에서 허용 기기와 비허용 기기를 각각 시험한다.
- Google OAuth로 본인 소유 일정의 조회·등록에 `calendar.events.owned`, 브리핑 발송에 `gmail.send`를 사용한다. 일정 권한은 다른 소유 캘린더에도 적용되므로 앱에서 쓰기 대상 ID를 비서 전용으로 제한한다. 수신자는 설정한 본인 주소로 고정한다.
- OAuth 토큰은 삼성 서버의 서비스 계정 전용 디렉터리(권한 0700)에 파일(0600)로 저장한다. DB와 개인 설정은 저장소 밖에 둔다. 로그에는 작업 ID, 처리 시각, 오류 유형만 남긴다.
- 외부 사용자용 OAuth 앱이 테스트 상태라면 이 권한 구성의 갱신 토큰은 7일 후 만료된다. 5주 차에 운영용 인증 조건을 확인하고 6주 차에 재인증 안내를 시험한다. Gmail 인증이 끊겨도 웹 화면에서 상태를 확인할 수 있어야 한다.

### 일지와 개인 기록

계획과 완료 항목은 날짜별로 기록한다. 새 일지에는 자동 영역의 시작과 끝을 표시한다. 기존 일지에 두 표시가 정확히 한 쌍 있을 때만 그 구간을 갱신한다. 표시가 없거나 손상되면 원본을 보존하고 확인을 요청한다. 파일 작성과 메일 발송의 성공 여부는 각각 기록한다.

## 4. 이후 확장

안정화 후 개인 블로그를 재개할 때는 `Blog/`에서 `publish: true`를 지정한 글과 참조된 공개 이미지만 별도 저장소로 내보낸다. GitHub Actions와 Quartz로 미리보기를 확인하고 발행한다. 맥북에서 Ollama를 이용한 로컬 요약도 선택 사항이다.

## 설계 참고 문서

- [Obsidian 기기별 동기화](https://obsidian.md/help/sync-notes) · [Remotely Save 동작과 제한](https://github.com/remotely-save/remotely-save) · [rclone WebDAV](https://rclone.org/commands/rclone_serve_webdav/)
- [Codex 원격 접속](https://learn.chatgpt.com/docs/remote-connections) · [ChatGPT의 맞춤 MCP 지원 범위](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
- [Google Calendar 권한](https://developers.google.com/workspace/calendar/api/auth) · [일정 알림](https://developers.google.com/workspace/calendar/api/concepts/reminders) · [Gmail 권한](https://developers.google.com/workspace/gmail/api/auth/scopes) · [OAuth 갱신 토큰 만료 조건](https://developers.google.com/identity/protocols/oauth2#expiration)
- [Ubuntu 덮개 동작 설정](https://manpages.ubuntu.com/manpages/noble/man5/logind.conf.5.html) · [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve)
- [Gmail 할당량](https://developers.google.com/workspace/gmail/api/guides/quotas) · [Calendar 할당량](https://developers.google.com/workspace/calendar/api/guides/quotas)
- [ChatGPT Plus와 API 과금](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus) · [개인 앱의 ChatGPT 연동](https://developers.openai.com/cookbook/articles/sign-in-with-chatgpt) · [Ollama 로컬 전용 설정](https://docs.ollama.com/faq)
- [Quartz 공개 문서 및 첨부 파일 필터](https://quartz.jzhao.xyz/features/private-pages) · [GitHub Pages 배포](https://quartz.jzhao.xyz/hosting)
