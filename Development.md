# 소스에서 빌드

[Wiki 홈](https://github.com/hanbong5938/pip/wiki/Home) · [구조 및 수명주기](https://github.com/hanbong5938/pip/wiki/Architecture)

## 개발 환경

- macOS 15.2 이상
- Swift 6 이상 툴체인: Xcode 16 이상 또는 Command Line Tools
- 배포 바이너리 대상: Apple Silicon(arm64)

SwiftPM의 단일 실행 파일 타깃 `Pip`을 사용합니다. `Package.swift`의 Swift 언어 모드는 6이며 별도 외부 패키지 의존성은 선언되어 있지 않습니다.

툴체인 확인:

```sh
swift --version
xcode-select -p
```

## 앱 번들 빌드 및 실행

```sh
git clone https://github.com/hanbong5938/pip.git
cd pip
bash scripts/build-app.sh release
open build/Pip.app
```

디버그 빌드는 다음과 같습니다.

```sh
bash scripts/build-app.sh debug
open build/Pip.app
```

설정 인수는 `debug` 또는 `release`입니다. 인수를 생략하면 `CONFIGURATION` 환경변수를 사용하고, 그것도 없으면 `release`입니다.

**주의:** 스크립트는 기존 `build/Pip.app`을 삭제하고 새 번들을 생성합니다. 해당 생성물 안에 보관한 파일은 유지되지 않습니다.

## 빌드 스크립트의 역할

`scripts/build-app.sh`는 다음 순서로 동작합니다.

1. `swift build --configuration <설정> --product Pip`으로 실행 파일을 빌드합니다.
2. SwiftPM이 생성한 실행 파일과 `Pip_*.bundle` 리소스 번들을 찾습니다.
3. `build/Pip.app`에 실행 파일, `Info.plist`, 앱 아이콘, 리소스 번들, 영어·한국어 `InfoPlist.strings`를 배치합니다.
4. `codesign --force --deep --sign -`로 ad-hoc 서명합니다.

이 과정은 Developer ID 서명이나 Apple 공증을 수행하지 않습니다. 배포 앱의 실행 허용과 캡처 권한은 [설치 안내](https://github.com/hanbong5938/pip/wiki/Installation)를 참고하세요.

SwiftPM 빌드만 확인하려면 아래 명령을 사용할 수 있지만, 이것만으로 `.app` 번들이 만들어지지는 않습니다.

```sh
swift build --configuration debug --product Pip
```

앱 실행과 권한·리소스 동작을 확인할 때는 `build/Pip.app`을 사용하세요.

## 리소스 수정

| 경로 | 용도 |
| --- | --- |
| `Sources/Pip/Resources/Video.metal` | Metal 영상 셰이더. SwiftPM 리소스 번들로 복사 |
| `Sources/Pip/Localization/en.lproj/Localizable.strings` | 영어 UI 문자열 |
| `Sources/Pip/Localization/ko.lproj/Localizable.strings` | 한국어 UI 문자열 |
| `Resources/Info.plist` | 앱 번들 메타데이터 |
| `Resources/en.lproj/InfoPlist.strings` | 영어 권한 안내 문자열 |
| `Resources/ko.lproj/InfoPlist.strings` | 한국어 권한 안내 문자열 |
| `Resources/AppIcon.icns` | 앱 아이콘 생성물 |
| `scripts/make-icon.swift` | 아이콘 생성 코드 |
| `docs/index.html`, `docs/ko/index.html` | 영어·한국어 GitHub Pages 웹사이트 |
| `wiki/` | 한국어 Wiki 문서 원본 |

UI 문자열은 `L10n.swift`를 통해 조회합니다. 현지화 키를 바꾸거나 추가하면 영어와 한국어 문자열을 함께 수정하세요. 권한 안내 문자열은 실행 파일 타깃의 문자열과 별도로 앱의 메인 번들에 포함됩니다.

아이콘을 다시 생성하려면:

```sh
swift scripts/make-icon.swift Resources/AppIcon.icns
```

리소스나 아이콘을 바꾼 뒤에는 앱 번들을 다시 빌드합니다.

## 변경 후 수동 확인

저장소의 `Package.swift`에는 테스트 타깃이 없습니다. 빌드 성공만으로 캡처·권한·패널 동작이 확인되지는 않습니다. 변경한 경로를 실제 앱에서 확인하세요.

- 앱을 실행하고 메뉴 막대 아이콘과 첫 창 목록 확인
- 앱 안의 목록과 시스템 선택기로 각각 원본 창 선택
- 원본 화면 변화가 PiP에 반영되는지 확인
- PiP를 두 개 띄워 서로 다른 창·프레임 레이트·불투명도로 사용
- 영역 적용·취소·초기화, 회전, 사용자 지정 크기 확인
- 클릭 통과를 켠 뒤 메뉴 또는 ⌃⌥P로 다시 해제
- 원본 창 닫기 옵션과 마지막 PiP 닫기·다시 표시 확인
- 다른 데스크톱에서의 동작은 원본 앱의 렌더링 제한과 구분하여 기록

이 목록은 확인 방법이며, 모든 배포 버전에서 이미 검증되었다는 의미는 아닙니다.

## 문서 수정

개요·설치 정보는 루트 `README.md`와 `README.ko.md`, 상세 한국어 문서는 `wiki/`에 있습니다. 사용자가 보는 동작을 바꾸면 관련 README와 Wiki 페이지도 함께 갱신하세요.

이 디렉터리는 앱 소스 저장소의 문서 원본이며, GitHub Wiki는 별도 Git 저장소입니다. 앱 저장소에 문서를 추가하는 것만으로 GitHub의 Wiki 탭에 게시되지는 않습니다.
