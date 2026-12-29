# Ubuntu 설치 USB를 만들 때 왜 Etcher를 쓸까?

[프로젝트 개요](../README.md) · [F01 설치 절차](F01.md)

**삼성 노트북이 전원을 켜자마자 USB에서 Ubuntu 설치 프로그램을 찾을 수 있도록 하기 위해서다.** Etcher는 Ubuntu가 미리 만들어 둔 부팅용 디스크 구조를 SanDisk USB에 그대로 기록한다. 이번에는 맥북에서 기록할 장치를 화면으로 확인하고, 기록한 내용까지 검증할 수 있어 Etcher를 선택했다.

## Finder로 ISO 파일을 복사하면 어떻게 될까?

같은 SanDisk 64GB USB에 같은 Ubuntu ISO를 넣어도 기록 방식에 따라 결과가 달라진다. ISO는 설치 파일과 부팅에 필요한 정보를 하나로 담은 디스크 이미지다.

| 작업 | USB에 남는 내용 | 삼성 노트북을 켰을 때 |
| --- | --- | --- |
| Finder에서 ISO 파일을 끌어다 놓기 | 기존 exFAT 파일 시스템에 `.iso` 파일 한 개가 추가된다. | 일반 USB에서는 펌웨어가 ISO 안의 설치 프로그램을 자동으로 열어 주지 않는다. |
| Etcher에서 ISO를 선택하고 Flash 실행 | USB의 시작 부분부터 Ubuntu 이미지에 담긴 파티션 정보와 부팅 파일이 기록된다. | 부팅 메뉴에서 USB를 선택하면 펌웨어가 부팅 파일을 읽어 Ubuntu 설치 프로그램을 시작할 수 있다. |

컴퓨터를 켜면 운영체제보다 먼저 **펌웨어(UEFI)**가 실행된다. 이 소프트웨어는 어느 장치에서 어떤 프로그램을 시작할지 결정한다. 예를 들어 Intel x86-64 PC가 UEFI 방식으로 USB에서 부팅할 때 찾는 기본 파일 경로는 `\EFI\BOOT\BOOTX64.EFI`다. 일반 USB에 ISO를 복사하면 이 파일은 여전히 ISO 안에 들어 있다. Etcher로 Ubuntu 이미지를 기록하면 UEFI가 USB에서 해당 경로를 읽을 수 있다.

그래서 **USB를 미리 FAT32로 포맷하거나 GPT를 직접 설정할 필요가 없다.** 이미지에 이미 필요한 구조가 들어 있다. 같은 이유로 기존 USB 자료는 기록 전에 다른 곳으로 옮겨야 한다.

## 맥북은 M1인데 왜 Ubuntu는 amd64를 받을까?

파일마다 **그 파일을 실행할 기기**를 기준으로 고르면 된다.

| 파일 | 실행할 기기 | 선택할 버전 |
| --- | --- | --- |
| Etcher 앱 | MacBook Air M1 | macOS Apple Silicon · arm64 |
| Ubuntu Server 설치 이미지 | 삼성 NT371B5J · Intel Core i3-4100M | Ubuntu Server 24.04 LTS · amd64 |

`amd64`는 Intel CPU에서도 사용하는 64비트 x86 아키텍처의 이름이다. 맥북은 ISO의 데이터를 USB에 기록할 뿐이다. Etcher는 CPU 형식을 변환하지 않으므로 ARM용 Ubuntu를 선택하면 기록 검증에 성공해도 이 삼성 노트북에서는 부팅할 수 없다.

## Etcher가 꼭 필요할까?

macOS에 내장된 `dd`로도 같은 이미지를 기록할 수 있다. 이 방법은 터미널에서 디스크 번호를 직접 지정하므로 번호를 잘못 입력하면 다른 디스크를 덮어쓸 수 있다. Etcher는 이미지와 대상 장치를 화면에서 확인할 수 있고 기록 후 검증까지 이어서 진행한다. 이번처럼 설치 USB 한 개를 만들 때 편리하고 무료다.

이미 Ventoy를 설치해 둔 USB라면 ISO 파일을 복사하는 방식도 가능하다. 이 경우에는 USB에 먼저 설치된 Ventoy가 부팅되어 ISO를 여는 역할을 맡는다. 이번 프로젝트에서는 Ubuntu 한 종류만 설치하므로 Etcher로 직접 기록한다.

## 기록이 끝나면 어디까지 확인한 걸까?

| 확인 단계 | 알 수 있는 것 |
| --- | --- |
| 맥에서 SHA-256 대조 | 내려받은 ISO가 Ubuntu 배포 목록의 체크섬과 일치하는지 확인한다. |
| Etcher의 기록 후 검증 | USB에 쓴 데이터를 다시 읽어 선택한 이미지와 일치하는지 확인한다. |
| 삼성에서 F10으로 USB 부팅 | 해당 노트북에서 실제로 Ubuntu 설치 화면이 뜨는지 확인한다. |

기록 후 macOS에서 디스크를 읽지 못한다는 안내가 뜰 수 있다. Etcher 검증이 끝났다면 **초기화를 누르지 말고 추출**한 뒤 삼성 노트북에서 부팅해 본다.

**USB 제작과 Windows 삭제는 별개다.** 맥에서 Etcher가 덮어쓰는 대상은 선택한 SanDisk 64GB다. 삼성에서 USB로 부팅해 설치 화면을 여는 것만으로 Windows가 지워지지는 않는다. 삼성의 250GB SATA 디스크 전체를 설치 대상으로 선택하고 변경을 최종 승인할 때 기존 Windows와 복구 파티션이 삭제된다. 설치를 마치면 USB를 빼고 내장 디스크로 부팅한다.

실제 제작 순서와 확인 명령은 [F01 설치 안내의 2절과 3절](F01.md)에 정리했다.

## 참고 자료

- [Ubuntu 공식 안내 · macOS에서 부팅 USB 만들기](https://ubuntu.com/os/docs/latest/how-to/installation/create-a-bootable-usb-stick/) — Etcher, dd, Ventoy 방식
- [Etcher 공식 사이트](https://etcher.io/) — 운영체제별 다운로드와 기록 단계
- [UEFI 사양 2.10 Errata A · Boot Manager](https://uefi.org/specs/UEFI/2.10_A/03_Boot_Manager.html) — 3.5.1.1절 이동식 매체의 기본 부팅 경로
- [Ubuntu 이미지 무결성 검증](https://documentation.ubuntu.com/security/software-integrity/image-verification/) — 체크섬과 배포 서명 확인
