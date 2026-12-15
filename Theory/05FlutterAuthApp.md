# Flutter Auth App

- [전체 구조](#전체-구조)
- [서버 주소](#서버-주소)
- [API 서비스](#api-서비스)
- [인증 서비스](#인증-서비스)
- [화면과 라우팅](#화면과-라우팅)
- [실기기 연결](#실기기-연결)

<br>

---

### 전체 구조

> Spring Boot 로그인 서버에 Flutter 앱을 연결해 회원가입, 로그인, 로그아웃을 하는 실습이다.

| 프로젝트 | 역할 |
| --- | --- |
| F04AuthBn | Spring Boot 인증 서버(포트 8090) |
| F04AuthFn | React 웹 클라이언트 |
| F04AuthApp | Flutter 모바일 클라이언트 |

<br>

웹과 앱이 같은 서버를 쓴다. 로그인에 성공하면 서버가 토큰(JWT)을 쿠키에 담아 보내고, 앱은 이 쿠키를 저장해 다음 요청부터 같이 보낸다.

<br>

- 예제 코드: [Flutter 앱 가이드](../F04AuthApp/app_guide.md) `강의 자료`, [단계별 작업 가이드](../F04AuthApp/step_by_step_guide.md) `강의 자료`, [서버 설정](../F04AuthBn/src/main/resources/application.properties)

---

### 서버 주소

> 에뮬레이터의 `localhost`는 에뮬레이터 자신이라서, PC의 서버에는 `10.0.2.2`로 접속한다.

| 실행하는 곳 | 서버 주소 |
| --- | --- |
| 에뮬레이터 | `10.0.2.2` (코드의 기본값) |
| 실제 휴대폰 | `--dart-define=SERVER_IP=PC의IP`로 지정 |

<br>

```dart
static const String _serverIp =
    String.fromEnvironment('SERVER_IP', defaultValue: '10.0.2.2');
static const String baseUrl = 'http://$_serverIp:8090';
```

<br>

- 예제 코드: [api_service.dart](../F04AuthApp/lib/services/api_service.dart), [IP 도우미](../F04AuthApp/lib/utils/ip_helper.dart)

---

### API 서비스

> 서버 요청을 모두 맡는 클래스이며 앱에서 객체를 하나만 만들어 함께 쓴다(싱글톤).

| 패키지 | 역할 |
| --- | --- |
| `dio` | HTTP 요청, 타임아웃, 인터셉터 |
| `cookie_jar`, `dio_cookie_manager` | 쿠키 저장과 자동 전송 |
| `path_provider` | 쿠키를 저장할 폴더 위치 |
| `shared_preferences` | 사용자 이름 같은 작은 값 저장 |

<br>

- 쿠키를 `PersistCookieJar`로 파일에 저장해서 앱을 다시 켜도 로그인이 유지된다.
- 제한 시간은 연결 5초, 응답 15초다.
- 앱을 시작할 때 `initialize()`를 한 번 부른다.

---

### 인증 서비스

> 인증 요청을 모아 둔 클래스이며 서버 주소 하나마다 메서드를 하나씩 둔다.

| 메서드 | 요청 | 역할 |
| --- | --- | --- |
| `join` | `POST /join` | 회원가입 |
| `login` | `POST /login` | 로그인, 쿠키 저장 |
| `logout` | `POST /logout` | 로그아웃 |
| `validateToken` | `GET /validate` | 토큰 유효성 확인 |
| `getUserInfo` | `GET /user` | 로그인한 사용자 정보 |
| `isLoggedIn` | 내부 확인 | 앱 시작 시 로그인 여부 판단 |

<br>

- 예제 코드: [auth_service.dart](../F04AuthApp/lib/services/auth_service.dart)

---

### 화면과 라우팅

> 로그인, 회원가입, 홈 화면을 `MaterialApp`의 `routes`에 이름으로 등록해 이동한다.

- 앱을 켜면 로그인 여부를 확인해 처음 화면(`initialRoute`)을 로그인이나 홈으로 정한다.
- 각 화면에는 입력값 검사, 처리 중 표시, 실패 안내가 있다.

<br>

- 예제 코드: [main.dart](../F04AuthApp/lib/main.dart), [로그인 화면](../F04AuthApp/lib/screens/login_screen.dart), [회원가입 화면](../F04AuthApp/lib/screens/join_screen.dart), [홈 화면](../F04AuthApp/lib/screens/home_screen.dart)

---

### 실기기 연결

> 실제 휴대폰에서 쓰려면 PC와 휴대폰이 같은 Wi-Fi에 연결되어 있어야 한다.

| 바꿀 것 | 방법 |
| --- | --- |
| 앱의 서버 주소 | `--dart-define`으로 PC의 IP 지정 |
| 서버 CORS | 접속을 허용할 주소 추가 |
| PC 방화벽 | 8090 포트 열기 |

<br>

- 예제 코드: [9단계 문서](../F04AuthApp/step9_apk_deploy_same_wifi_optional.md) `강의 자료`, [React 로그인](../F04AuthFn/src/components/Login.jsx)
