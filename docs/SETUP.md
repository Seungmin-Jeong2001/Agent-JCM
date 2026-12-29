# Agent-JCM · 삼성 노트북 구축과 iCloud 이전

[개요](../README.md) · [설계](DESIGN.md) · [작업 일정](ROADMAP.md)

이 절차는 한 대의 새 Ubuntu 서버와 `JCM`이라는 Vault를 기준으로 한다. 먼저 소량의 테스트 자료로 전 과정을 확인한다. 실제 이전에는 테스트와 구분되는 빈 Vault를 쓴다.

명령에 쓰인 `server-admin`과 `home-server`는 예시다. 실제 관리자 계정과 접속 가능한 호스트명으로 바꾼다. 서비스 설치 명령은 로컬 프로젝트의 `deploy/`와 `tools/` 파일이 준비된 경우에만 실행한다.

## 1. 운영체제와 네트워크

1. [F01 설치 안내](F01.md)에 따라 MacBook Air M1에서 Etcher로 SanDisk USB를 만들고 삼성 노트북의 250GB SATA 디스크에 Ubuntu Server를 설치한다. SMART 검사는 설치 후 실제 Vault 이전 전에 수행한다. 호스트는 `home-server`, 설치 관리자 예시는 `server-admin`이다. `jcm`은 2절에서 만드는 서비스 계정으로 남겨 둔다. 집 Wi-Fi에서 재부팅 후 자동 연결과 덮개를 닫은 상태의 SSH 접속을 확인한다.
2. F02에서 [Tailscale Linux 설치 안내](https://tailscale.com/docs/install/linux)에 따라 서버와 본인 기기를 등록한다. 초기 설정 중에만 LAN 주소로 직접 SSH를 사용한다. 이후 집 안팎에서 Tailscale 주소로 일반 OpenSSH 관리 키 접속을 별도 세션에서 확인하고, 성공한 뒤 LAN 직접 접속과 비밀번호 인증을 제한한다. [개발 현황 3절](STATUS.md)에 접속 방식과 전환 기준을 정리했다. 공유기 포트 포워딩과 Funnel은 사용하지 않는다.
3. [접근 정책](https://tailscale.com/docs/features/access-control)의 전체 허용 규칙을 점검한다. 관리 기기만 TCP 22, 동기화 기기만 TCP 443에 접근하도록 제한하고 허용·비허용 기기에서 모두 확인한다. Tailscale 정책은 일반 LAN의 SSH 접근을 차단하지 않는다. 로컬 콘솔을 확보하고 호스트 방화벽과 SSH 인증 정책을 별도로 검증한다.

## 2. WebDAV 서비스 설치

관리자 계정으로 이 프로젝트의 `deploy/`와 `tools/`를 서버로 복사한다. 다음 명령은 **Ubuntu 서버의 프로젝트 루트**에서 실행한다. 새 전용 계정 `jcm`을 만드는 초기 설치용이다. 기존 동명 계정이 있다면 소유권과 용도를 먼저 확인한다.

```bash
sudo apt update
sudo apt install rclone apache2-utils python3
sudo useradd --system --user-group --create-home --home-dir /var/lib/jcm --shell /bin/sh jcm
sudo install -d -o root -g jcm -m 0750 /etc/jcm /srv/jcm
sudo install -d -o jcm -g jcm -m 0700 /srv/jcm/dav
sudo touch /etc/jcm/webdav.htpasswd
sudo chown root:jcm /etc/jcm/webdav.htpasswd
sudo chmod 0640 /etc/jcm/webdav.htpasswd
sudo htpasswd -B /etc/jcm/webdav.htpasswd obsidian
sudo install -m 0644 deploy/jcm-webdav.service /etc/systemd/system/jcm-webdav.service
sudo systemd-analyze verify /etc/systemd/system/jcm-webdav.service
sudo systemctl daemon-reload
sudo systemctl enable --now jcm-webdav.service
sudo systemctl status jcm-webdav.service --no-pager
tailscale serve status
```

전용 비밀번호는 `htpasswd` 안내에서 입력한다. Tailscale Serve에 기존 서비스가 있는 서버라면 포트를 분리한다. 루프백에서 아래 인증 검사를 통과해야 한다.

```bash
curl -i -X PROPFIND -H 'Depth: 0' http://127.0.0.1:8787/
curl -i -u obsidian -X PROPFIND -H 'Depth: 0' http://127.0.0.1:8787/
```

첫 요청은 401, 비밀번호를 입력한 두 번째 요청은 207이 기대값이다. 통과하면 접근 정책과 기존 Serve 구성을 확인한 뒤 `sudo tailscale serve --bg http://127.0.0.1:8787`을 실행한다. `tailscale serve status`에 나온 HTTPS 주소로 허용 기기에서 같은 검사를 하고 비허용 기기에서는 접속이 차단되는지 확인한다. 실패하면 `sudo journalctl -u jcm-webdav.service -n 50 --no-pager`와 `tailscale serve status`를 확인한다.

## 3. 기기마다 한 번 설정하기

1. Obsidian에서 iCloud 외부에 `JCM-Test`라는 **새 로컬 Vault**를 만든다. iPhone·iPad에서는 iCloud 저장을 끈다. Mac에서는 iCloud가 관리하는 데스크탑과 문서 폴더를 피한다.
2. 각 기기의 커뮤니티 플러그인에서 Remotely Save를 설치하고 활성화한다. WebDAV를 선택하고 Serve가 출력한 HTTPS 루트 주소, 사용자 `obsidian`, 전용 비밀번호를 입력한다.
3. 기본 원격 폴더 이름을 쓴다. 플러그인이 Vault 이름을 경로에 추가하므로 주소 끝에 Vault 이름을 중복 입력하지 않는다. 플러그인 암호화는 끄고 `.obsidian` 설정 동기화는 제외한다.
4. 맥북에서 한글 노트와 이미지, PDF, 내부 링크를 만들고 수동 동기화한다. 서버의 `/srv/jcm/dav/JCM-Test/`에서 평문 Markdown과 첨부 파일을 확인한다.
5. 다음 기기에서 같은 이름의 빈 로컬 Vault로 연결한다. 동기화 미리보기에서 원격 파일 삭제가 보이면 중단한다. 내려받은 노트를 수정해 맥북에서 확인하고 각 기기마다 반복한다.
6. 앱을 열었을 때와 저장 후 자동 동기화를 설정한다. 앱이 백그라운드에 있는 동안에는 자동 동기화가 멈출 수 있다. 기기를 바꾸기 직전 수동 동기화로 상태를 확인한다.

## 4. iCloud에서 이전하기

- [ ] 모든 기기에서 기존 Vault 편집을 잠시 멈추고, Mac에 iCloud 원본과 첨부 파일을 모두 다운로드한다. 오프라인에서 몇 개의 PDF와 이미지를 열어 본다.
- [ ] 원본 전체를 iCloud와 동기화 대상 밖의 별도 장치에 복사한다. 숨김 설정 폴더도 보관한다. 이 복사본에서 시험 문서를 복구해 본다.
- [ ] 맥북에서 새 로컬 `JCM` Vault를 만들고 기존 노트·첨부·캔버스의 상대 경로를 유지해 복사한다. 플러그인과 설정은 기기별로 구성한다. 밑줄로 시작하는 폴더가 있다면 동기화 설정을 확인한다.
- [ ] 맥북 한 대에서 먼저 3절의 설정을 적용하고 새 서버 폴더로 올린다. 기존 iCloud 폴더에는 이 플러그인을 연결하지 않는다.
- [ ] 원본과 서버의 상대 경로, 파일 수, 본문과 첨부의 해시를 비교한다. 아래 예시는 맥북에서 실행한다. `SOURCE`는 실제 기존 Vault로 바꾼다. 서버의 관리 계정으로 sudo가 가능한 환경을 가정한다.
- [ ] 누락된 자료와 파일명 충돌을 해결하고 다른 기기를 한 대씩 추가한다. 시험한 방식으로 양방향을 확인한다. 기존 iCloud 원본은 검증 기간 동안 보관한다.

```bash
SOURCE="/기존/iCloud/Vault"
rsync -rcni --exclude='.obsidian/' --exclude='.trash/' --exclude='.DS_Store' \
  --rsync-path='sudo -n -u jcm rsync' "$SOURCE/" server-admin@home-server:/srv/jcm/dav/JCM/
rsync -rcni --exclude='.obsidian/' --exclude='.trash/' --exclude='.DS_Store' \
  --rsync-path='sudo -n -u jcm rsync' server-admin@home-server:/srv/jcm/dav/JCM/ "$SOURCE/"
```

양방향으로 차이만 출력한다. **두 명령 모두 모의 실행 옵션 `-n`을 유지한다.** 두 번째는 서버에만 존재하는 파일도 찾는다. 각각 종료 코드가 0이고 예상 밖 차이가 없어야 하며, 제외 경로는 별도 백업에서 확인한다. 원격 sudo에 비밀번호가 필요한 경우 서버에서 권한을 완화하지 말고 관리자가 별도로 검증용 복사본을 만든 뒤 로컬 경로끼리 비교한다. 운영체제 간 한글 파일명 정규화와 대소문자 차이도 확인한다.

**복구** — 서버 동기화를 멈추고 각 기기의 미전송 수정본을 별도 보관한다. 검증한 백업을 새 위치에 복구해 원본과 대조한 뒤 한 기기부터 다시 연결한다. 전환 중 문제가 있으면 기존 iCloud Vault로 돌아가고 새로 작성한 글만 비교해 합친다. 운영 중에도 별도 장치에 날짜별 백업을 남기고 월 1회 복구를 시험한다.

## 5. 맥북 Codex에서 서버로 저장

실제 Vault를 검증한 뒤 아래를 진행한다. 테스트할 때는 아래의 서버 경로에서 `JCM`을 `JCM-Test`로 바꾼다.

**삼성 서버**에서 도구를 설치한다. 전용 키는 이 도구 하나만 실행한다.

```bash
sudo install -m 0755 tools/save_note.py /usr/local/bin/jcm-save-note
sudo -u jcm mkdir -p /srv/jcm/dav/JCM/00-Inbox/GPT
sudo install -d -o root -g jcm -m 0750 /var/lib/jcm/.ssh
sudo touch /var/lib/jcm/.ssh/authorized_keys
sudo chown root:jcm /var/lib/jcm/.ssh/authorized_keys
sudo chmod 0640 /var/lib/jcm/.ssh/authorized_keys
```

**맥북**에서 전용 키를 만든다. 이미 쓰는 키가 있으면 덮어쓰지 않고 다른 이름을 쓴다.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/jcm-note -C jcm-note
cat ~/.ssh/jcm-note.pub
```

**삼성 서버**에서 `sudoedit /var/lib/jcm/.ssh/authorized_keys`로 다음 한 줄을 추가한다. `ssh-ed25519`부터 끝까지는 방금 출력한 공개키 전체로 교체한다.

```text
restrict,command="/usr/bin/python3 /usr/local/bin/jcm-save-note --inbox /srv/jcm/dav/JCM/00-Inbox/GPT" ssh-ed25519 PUBLIC_KEY jcm-note
```

**맥북**의 `~/.ssh/config`에 전용 별칭을 추가한다. 서버 이름은 실제 Tailscale DNS 이름에 맞춘다.

```sshconfig
Host jcm-note
    HostName home-server
    User jcm
    IdentityFile ~/.ssh/jcm-note
    IdentitiesOnly yes
    RequestTTY no
```

다음 예시로 전송을 확인한다. 최초 접속 시 서버 호스트 키를 대조한다. 맥북의 Codex가 이 프로젝트에서 저장을 요청받으면 같은 방식으로 문서를 작성해 표준 입력으로 전송한다.

```bash
ssh -T jcm-note <<'JSON'
{"title":"첫 동기화 확인","markdown":"# 첫 동기화 확인\n\n삼성 서버에서 작성한 노트입니다.\n"}
JSON
```

`created`를 확인한 뒤 같은 요청을 반복하면 `already_saved`가 반환된다. 다른 본문을 같은 제목으로 보내면 `name_conflict`가 반환된다. 휴대폰에서 Obsidian을 열고 동기화해 `00-Inbox/GPT/첫 동기화 확인.md`를 확인한다.

> 요청 예시 — “오늘 대화 내용을 기술 노트로 정리해서 JCM에 저장해 줘. 프로젝트의 SETUP.md 5절에 따라 jcm-note로 전송하고 서버가 반환한 파일명을 알려 줘.”

이 키는 일반 로그인이나 원격 프로젝트 탐색용으로 쓰지 않는다. 직접 SSH 프로젝트를 열려면 별도의 사용자와 셸이 필요하다.
