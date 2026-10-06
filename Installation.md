# 설치 및 첫 실행

[Wiki 홈](https://github.com/hanbong5938/pip/wiki/Home) · 다음: [사용법](https://github.com/hanbong5938/pip/wiki/Usage)

## 요구 사항

| 항목 | 요구 사항 |
| --- | --- |
| 하드웨어 | Apple Silicon(arm64) Mac. 배포 바이너리는 arm64 전용 |
| 운영체제 | macOS 15.2 이상 |
| 권한 | 앱 안의 창 목록과 목록을 통한 캡처에는 화면 기록 권한 필요 |
| 소스 빌드 | Swift 6 이상 툴체인. [빌드 안내](https://github.com/hanbong5938/pip/wiki/Development) 참고 |

## Homebrew 설치

개인 tap인 [hanbong5938/homebrew-tap](https://github.com/hanbong5938/homebrew-tap)에서 제공합니다.

```sh
brew install --cask hanbong5938/tap/pip
```

설치 후 응용 프로그램 폴더에서 `Pip.app`을 실행합니다.

삭제하려면:

```sh
brew uninstall --cask pip
```

## 직접 다운로드

1. [Releases](https://github.com/hanbong5938/pip/releases)에서 `PiP-v<버전>-macos-arm64.zip`과 같은 릴리스의 `SHA256SUMS.txt`를 받습니다.
2. 두 파일이 있는 디렉터리에서 체크섬을 확인합니다.

   ```sh
   shasum -a 256 -c SHA256SUMS.txt
   ```

   다운로드한 ZIP의 결과가 `OK`인지 확인하세요. 목록에 있는 다른 파일을 받지 않았다면 그 파일에 대해서는 파일 없음 오류가 날 수 있습니다. 다운로드한 ZIP의 체크섬이 다르면 실행하지 마세요.

3. ZIP의 압축을 풀고 `Pip.app`을 `/Applications`로 옮깁니다.
4. `Pip.app`을 실행합니다.

## 서명 및 Gatekeeper

PiP는 **ad-hoc 서명**만 되어 있습니다. Developer ID 서명과 Apple 공증은 받지 않았습니다.

macOS가 실행을 막으면 다운로드 출처와 체크섬을 확인한 경우에만 **시스템 설정 → 개인정보 보호 및 보안 → 그래도 열기**로 허용하세요. 시스템 보안 기능을 전체적으로 비활성화할 필요는 없습니다.

## 화면 기록 권한

앱을 실행하면 메뉴 막대 아이콘과 창 목록이 있는 PiP 창이 나타납니다. Dock 아이콘이 없는 것은 정상입니다.

창을 선택하는 방법은 두 가지입니다.

| 방법 | 권한 및 동작 |
| --- | --- |
| PiP 창의 목록 또는 메뉴 막대의 **창 선택 ▸** | ScreenCaptureKit으로 창 목록을 조회하므로 화면 기록 권한 필요 |
| **시스템 선택기 사용…** | macOS 선택기에서 사용자가 창을 허용. 앱 안의 목록에 필요한 권한 없이 사용 가능 |

목록 대신 **시스템 설정 열기**가 보이면 해당 버튼으로 권한 설정을 엽니다. 시스템이 재실행을 요구하면 PiP를 종료한 뒤 다시 실행합니다.

시스템 선택기는 한 번에 하나의 PiP에서만 열 수 있습니다. 창별 허용만 있는 화면 기록 권한 상태의 동작은 아직 검증되지 않았습니다.

## 첫 캡처 확인

1. 계속 화면이 갱신되는 원본 창을 현재 데스크톱에 둡니다.
2. 목록 또는 시스템 선택기로 해당 창을 선택합니다.
3. PiP에 원본 화면이 표시되고 원본의 변화가 반영되는지 확인합니다.
4. PiP 위에 마우스를 올려 창 선택·영역 선택·닫기 컨트롤을 확인합니다.

문제가 있으면 [문제 해결](https://github.com/hanbong5938/pip/wiki/Troubleshooting)을 참고하세요.
