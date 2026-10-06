# 구조 및 수명주기

[Wiki 홈](https://github.com/hanbong5938/pip/wiki/Home) · [소스에서 빌드](https://github.com/hanbong5938/pip/wiki/Development)

## 구성 요소

코드는 `Sources/Pip/`에 있습니다.

| 파일 / 구성 요소 | 책임 |
| --- | --- |
| `Main.swift` | 앱 진입점 |
| `AppController.swift` | 앱 수명주기, 메뉴 막대, 설정 창, 전역 단축키 |
| `PiPManager.swift` | PiP 생성·제거, 배치, 창 프레임 슬롯, 공통 클릭 통과, 전체 종료 |
| `PiPSession.swift` | PiP 하나의 패널·렌더러·캡처 연결, 개별 상태와 옵션 |
| `FloatingPanelController.swift` | 항상 위 패널, 호버 컨트롤, 크기, 클릭 통과 배지 |
| `WindowListView.swift` | PiP 내부 창 목록 UI |
| `WindowCatalog.swift` | `SCShareableContent`로 현재 캡처 가능한 창 조회 |
| `CaptureSession.swift` | 시스템 선택기, 캡처 스트림, 소스 변경·중지·복구 |
| `CaptureFrame.swift`, `CaptureState.swift` | 프레임 전달 데이터와 캡처 상태 |
| `FrameRenderer.swift` | Metal 텍스처·렌더링, 프레임과 GPU 리소스 수명 관리 |
| `Resources/Video.metal` | 영상 표시 셰이더 |
| `CropSelectionView.swift` | 영상 위 영역 선택 UI |
| `VideoRotation.swift` | 0° / 90° / 180° / 270° 회전 상태 |
| `AppSettings.swift` | `UserDefaults` 기반 앱 설정과 프레임 레이트 선택지 |
| `SettingsWindowController.swift` | SwiftUI 설정 창 |
| `LoginItem.swift` | `SMAppService.mainApp` 로그인 항목 |
| `GlobalHotKey.swift` | ⌃⌥P 전역 단축키 |
| `ScreenCapturePermission.swift` | 화면 기록 권한 확인 |
| `L10n.swift`, `PipResources.swift` | 현지화 문자열 및 앱·SwiftPM 리소스 조회 |

## 캡처에서 표시까지

1. 창 목록 또는 `SCContentSharingPicker`에서 원본 창을 선택합니다.
2. 해당 `PiPSession`의 `CaptureSession`이 ScreenCaptureKit 스트림을 관리합니다.
3. 캡처 콜백이 `CaptureFrame`을 해당 `FrameRenderer`에 전달합니다.
4. 렌더러가 Core Video 픽셀 버퍼를 Metal 텍스처로 사용해 `MTKView`에 그립니다.
5. `FloatingPanelController`가 영상 뷰를 항상 위 패널에 표시합니다.

캡처 영역과 프레임 레이트는 캡처 세션의 설정입니다. 회전은 렌더링 단계의 표시 전용 설정입니다. 패널의 영상 크기에 맞춰 캡처 출력 크기를 갱신합니다.

캡처 화면 저장·네트워크 전송과 오디오 캡처는 이 앱의 기능이 아닙니다.

## 상태 소유권

| 범위 | 소유 상태 |
| --- | --- |
| 앱 전체 | PiP 목록, 클릭 통과, 메뉴 막대, 전역 단축키, 설정 |
| PiP 하나 | 원본 창, 캡처 영역, 프레임 레이트, 불투명도, 회전, 패널 |
| macOS 공유 선택기 | 앱 전체가 공유하는 선택기 활성화와 현재 선택 요청 |
| macOS 로그인 항목 서비스 | 로그인 시 실행 등록 및 승인 상태 |

`AppController`, `PiPManager`, `PiPSession`, `CaptureSession`의 UI·세션 제어는 메인 액터에서 수행합니다. 캡처 샘플은 별도 큐에서 들어오고, 렌더러의 공유 프레임 상태는 잠금으로 보호합니다. GPU 작업이 끝날 때까지 해당 픽셀 버퍼와 텍스처 리소스를 유지합니다.

## 여러 PiP의 불변 조건

`PiPManager`는 생성 순서대로 세션을 관리합니다.

- 한 번 PiP가 만들어지면 마지막 PiP를 닫아도 빈 세션 하나를 숨겨서 유지합니다.
- 닫힌 패널의 캡처는 중지합니다.
- 마지막 PiP가 아닌 세션을 제거할 때는 캡처와 렌더러 종료가 끝날 때까지 해당 세션을 유지합니다.
- 제거 중인 세션의 프레임 저장 슬롯은 종료가 끝나기 전까지 재사용하지 않습니다.
- 클릭 통과를 바꾸면 현재 PiP뿐 아니라 이후 생성되는 PiP에도 같은 상태를 적용합니다.

프레임 저장 이름은 슬롯 0의 `pip.panel`, 이후 슬롯의 `pip.panel.<번호>`입니다. 슬롯은 가장 작은 빈 번호부터 재사용하므로 창 위치 저장은 원본 앱 이름에 연결된 것이 아닙니다.

## 선택기와 캡처의 경계

`SCContentSharingPicker.shared`는 앱 전체 공유 객체지만 캡처 스트림은 PiP별로 존재합니다. 선택기를 표시한 세션만 스트림 없는 선택기 이벤트를 소비하도록 소유권을 관리합니다. 선택 요청은 하나씩 진행하되 여러 PiP의 캡처는 동시에 유지할 수 있습니다.

원본 변경은 이전 원본에만 의미가 있는 캡처 영역을 초기화합니다. 프레임 레이트·회전은 같은 PiP에서 원본을 바꾸어도 유지합니다.

## 설정과 복원

`AppSettings`는 기본 프레임 레이트·불투명도, 원본 창 닫힘 옵션, 전역 단축키 활성화 여부를 `UserDefaults`로 관리합니다. 새 `PiPSession` 생성 시 기본 프레임 레이트와 불투명도를 읽습니다.

패널의 위치·크기는 저장하지만 회전은 저장하지 않습니다. 로그인 시 실행은 `UserDefaults` 값 대신 `SMAppService.mainApp.status`를 기준으로 표시합니다.

## 변경 시 주의할 경계

- PiP별 상태를 앱 공통 상태에 넣으면 여러 PiP 사이에 설정이 섞일 수 있습니다.
- 공유 선택기를 PiP마다 독립 객체처럼 다루면 선택기 이벤트가 잘못된 세션에 적용될 수 있습니다.
- 세션을 즉시 해제하거나 슬롯을 일찍 재사용하면 진행 중인 종료와 새 패널의 수명이 겹칠 수 있습니다.
- 캡처 콜백과 GPU 완료 콜백에서 AppKit 객체를 직접 다루지 않도록 기존 액터·잠금 경계를 유지합니다.
- 다른 데스크톱에서 원본 앱이 렌더링하지 않는 문제는 패널의 표시 위치만 바꾸어 해결할 수 없습니다.
