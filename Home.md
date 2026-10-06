# PiP Wiki

PiP는 macOS 앱 창을 작은 **항상 위에 표시되는 화면 속 화면(PiP)** 창으로 보여주는 메뉴 막대 앱입니다. ScreenCaptureKit으로 창을 캡처하고 Metal로 렌더링합니다. Python 패키지 관리자 `pip`와는 다른 프로젝트입니다.

> **실험적 프리뷰**: PiP 창은 모든 데스크톱(Spaces)에 표시되지만, 원본 앱이 다른 데스크톱에서 렌더링을 멈추면 PiP 화면도 멈춥니다. 자세한 내용은 [문제 해결 및 알려진 제한](https://github.com/hanbong5938/pip/wiki/Troubleshooting)을 참고하세요.

## 문서 안내

| 문서 | 내용 |
| --- | --- |
| [설치 및 첫 실행](https://github.com/hanbong5938/pip/wiki/Installation) | 요구 사항, Homebrew·직접 설치, 서명, 화면 기록 권한 |
| [사용법](https://github.com/hanbong5938/pip/wiki/Usage) | 창 선택, 여러 PiP, 영역 선택, 클릭 통과, 크기·회전 |
| [설정 및 단축키](https://github.com/hanbong5938/pip/wiki/Settings) | PiP별 메뉴, 공통 메뉴, 기본값, 키보드 조작 |
| [문제 해결 및 알려진 제한](https://github.com/hanbong5938/pip/wiki/Troubleshooting) | 화면 정지, 권한, 조작·로그인 문제, 지원하지 않는 기능 |
| [소스에서 빌드](https://github.com/hanbong5938/pip/wiki/Development) | 개발 환경, 앱 번들 생성, 리소스·현지화 수정 |
| [구조 및 수명주기](https://github.com/hanbong5938/pip/wiki/Architecture) | 주요 구성 요소, 캡처·렌더링 흐름, 세션 경계 |

## 빠른 시작

1. Apple Silicon Mac과 macOS 15.2 이상을 준비합니다.
2. Homebrew로 설치합니다.

   ```sh
   brew install --cask hanbong5938/tap/pip
   ```

3. `Pip.app`을 실행하고 PiP 창의 목록에서 표시할 창을 선택합니다. 목록에 필요한 화면 기록 권한이 없으면 **시스템 설정 열기**로 권한을 허용하거나 **시스템 선택기 사용…**을 선택합니다.
4. PiP 창의 배경을 드래그해 이동하고 가장자리를 드래그해 크기를 조절합니다.
5. 여러 창을 보고 싶으면 메뉴 막대에서 **새 PiP**를 선택합니다.

## 기능 범위

- PiP마다 원본 창, 캡처 영역, 프레임 레이트, 불투명도, 회전, 크기를 따로 설정합니다.
- 클릭 통과는 모든 PiP에 함께 적용하며, 전역 단축키 **⌃⌥P**로 전환합니다.
- Dock 아이콘 없이 메뉴 막대에서 제어합니다. UI 언어는 시스템 언어에 따라 한국어 또는 영어입니다.
- 캡처한 화면을 저장하거나 네트워크로 전송하지 않습니다.
- 오디오 캡처와 PiP에서 원본 창으로의 클릭·키 입력 전달은 지원하지 않습니다.

## 프로젝트 링크

- [소스 저장소](https://github.com/hanbong5938/pip)
- [한국어 README](https://github.com/hanbong5938/pip/blob/main/README.ko.md)
- [웹사이트](https://hanbong5938.github.io/pip/ko/)
- [릴리스 다운로드](https://github.com/hanbong5938/pip/releases)
- [이슈](https://github.com/hanbong5938/pip/issues)
- [MIT 라이선스](https://github.com/hanbong5938/pip/blob/main/LICENSE)

이 문서는 저장소의 현재 README와 구현을 기준으로 작성되었습니다. 배포 버전과 메뉴·동작이 다르면 해당 버전의 README도 확인하세요.
