# Flutter Init

- [Flutter란](#flutter란)
- [프로젝트 구조](#프로젝트-구조)
- [실행](#실행)
- [Android 빌드](#android-빌드)
- [iOS 빌드](#ios-빌드)

<br>

---

### Flutter란

> Flutter는 Dart 언어 하나로 Android, iOS, 웹, 데스크톱 앱을 모두 만들 수 있는 UI 프레임워크다.

화면에 보이는 것은 전부 위젯(Widget)으로 만든다.

<br>

| 구분 | 내용 |
| --- | --- |
| 언어 | Dart |
| 화면 단위 | 위젯 트리 |
| 화면 그리기 | Flutter가 직접 그려 기기마다 같은 모양 |
| 핫 리로드 | 코드를 저장하면 화면에 바로 반영 |
| 개발 도구 | Flutter SDK, Android Studio 또는 VS Code |
| 환경 점검 | `flutter doctor` |

---

### 프로젝트 구조

> `flutter create`로 프로젝트를 만들면 코드 폴더와 기기별 설정 폴더가 함께 생긴다.

| 위치 | 역할 |
| --- | --- |
| `lib/` | 직접 작성하는 코드 |
| `lib/main.dart` | `main()` 함수가 있는 시작점 |
| `test/` | 위젯 테스트 |
| `android/`, `ios/`, `web/`, `windows/`, `linux/`, `macos/` | 기기별 설정(앱 이름, 아이콘, 권한) |
| `pubspec.yaml` | 이름, SDK 버전, 패키지, 에셋 선언 |
| `pubspec.lock` | 설치된 패키지 버전 고정 |
| `analysis_options.yaml` | 코드 검사 규칙(lint) |

<br>

- 예제 코드: [main.dart](../F00Init/lib/main.dart), [pubspec.yaml](../F00Init/pubspec.yaml), [프로젝트 구조 문서](../F00Init/01_PROJECT_STRUCTURE.md) `강의 자료`

---

### 실행

> 패키지를 내려받은 다음 실행하면 연결된 휴대폰이나 에뮬레이터에 앱이 뜬다.

```bash
flutter doctor
flutter devices
flutter pub get
flutter run
```

<br>

앱이 켜진 상태에서 터미널에 아래 키를 누른다.

| 키 | 동작 |
| --- | --- |
| `r` | 핫 리로드, 바뀐 화면만 반영 |
| `R` | 핫 리스타트, 처음부터 다시 시작 |

---

### Android 빌드

> 안드로이드에 설치하는 파일을 APK라고 한다.

```bash
flutter build apk --release
flutter build apk --release --split-per-abi
```

<br>

결과 파일은 `build/app/outputs/flutter-apk`에 생기며, `--split-per-abi`를 붙이면 기기 종류별로 나뉘어 용량이 줄어든다.

<br>

| 바꿀 것 | 위치 |
| --- | --- |
| 앱 이름 | `AndroidManifest.xml`의 label |
| 아이콘 | `mipmap` 폴더 |
| 서명 | `key.properties`, `build.gradle` |

<br>

> 스토어에 올리려면 키스토어를 만들어 서명해야 한다. 키스토어와 `key.properties`는 저장소에 올리지 않는다.

<br>


<br>

- 예제 코드: [APK 빌드 문서](../F00Init/02_FLUTTER_APK_BUILD.md) `강의 자료`

---

### iOS 빌드

> iOS 앱을 만들려면 Mac, Xcode, Apple 개발자 계정이 있어야 한다.

개발할 때는 시뮬레이터에서 실행한다.

<br>

| 배포 방법 | 순서 |
| --- | --- |
| Xcode | 서명과 팀 설정, Archive 생성, `.ipa` 내보내기 |
| 명령어 | `flutter build ipa` |

<br>

만든 파일은 App Store Connect에 올린다.

<br>


<br>

- 예제 코드: [iOS 빌드 문서](../F00Init/03_FLUTTER_IOS_BUILD.md) `강의 자료`
