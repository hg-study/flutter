# Flutter Advanced

- [상태 관리 Provider](#상태-관리-provider)
- [비동기 UI](#비동기-ui)
- [로컬 저장소](#로컬-저장소)
- [이미지 선택](#이미지-선택)
- [HTTP 통신](#http-통신)

<br>

---

### 상태 관리 Provider

> Provider는 여러 화면이 함께 쓰는 값을 앱 위쪽에 두고, 아래 화면들이 가져다 쓰게 해 주는 패키지다.

값을 담는 클래스를 만들고, 값을 바꾼 다음에는 `notifyListeners()`를 불러야 화면도 같이 바뀐다.

```dart
class CounterProvider extends ChangeNotifier {
  int _count = 0;
  int get count => _count;

  void increment() {
    _count++;
    notifyListeners(); // 화면에 바뀌었다고 알림
  }
}
```

<br>

앱을 시작할 때 이 클래스를 가장 바깥에 감싸야 안쪽의 모든 화면에서 쓸 수 있다.

```dart
runApp(
  ChangeNotifierProvider(
    create: (_) => CounterProvider(),
    child: const MyApp(),
  ),
);
```

<br>

클래스가 여러 개면 `MultiProvider`로 한 번에 감싼다.

<br>

| 값 꺼내기 | 의미 |
| --- | --- |
| `Consumer<T>` | 값이 바뀌면 이 부분만 다시 그림 |
| `context.watch<T>()` | 값을 읽고, 바뀌면 다시 그림 |
| `context.read<T>()` | 읽기만 함, 버튼 이벤트 안에서 사용 |
| `Provider.of<T>(context, listen: false)` | `read`와 같이 읽기만 함 |

<br>

- 예제 코드: [기본](../F03Advanced/lib/ch01_state_management/ch01-01_provider_basic.dart), [여러 Provider](../F03Advanced/lib/ch01_state_management/ch01-02_provider_multiple.dart), [할 일 예제](../F03Advanced/lib/ch01_state_management/ch01-04_todo_example.dart)

---

### 비동기 UI

> 서버 응답처럼 늦게 도착하는 값은 `FutureBuilder`로 화면에 그린다.

| 상태 확인 | 보여 줄 것 |
| --- | --- |
| `snapshot.connectionState` | 로딩 표시 |
| `snapshot.hasData` | 데이터 |
| `snapshot.hasError` | 오류 문구 |

<br>

| 상황 | 쓰는 것 |
| --- | --- |
| 값이 한 번 도착 | `FutureBuilder` |
| 값이 계속 도착 | `StreamBuilder` |
| 일정 시간마다 반복 | `Timer` |

<br>

> `Timer`는 화면이 닫힐 때 `cancel()`로 멈춘다.

<br>

- 예제 코드: [FutureBuilder](../F03Advanced/lib/ch02_async_handling/ch02-01_futurebuilder_basic.dart), [상태별 처리](../F03Advanced/lib/ch02_async_handling/ch02-02_futurebuilder_states.dart), [StreamBuilder](../F03Advanced/lib/ch02_async_handling/ch02-03_streambuilder_basic.dart), [Timer](../F03Advanced/lib/ch02_async_handling/ch02-04_timer_example.dart)

---

### 로컬 저장소

> 앱을 껐다 켜도 남아야 하는 값은 휴대폰에 저장한다.

| 저장할 것 | 쓰는 것 |
| --- | --- |
| 설정값처럼 작은 값 | `shared_preferences` |
| 파일 | `path_provider`로 폴더 위치를 얻고 `File`로 읽고 쓰기 |

<br>

`shared_preferences`에는 문자열, 숫자, 참/거짓, 문자열 목록을 이름을 붙여 저장한다.

```dart
final prefs = await SharedPreferences.getInstance();
await prefs.setBool('dark', true);
final dark = prefs.getBool('dark') ?? false;
```

<br>

- 예제 코드: [shared_preferences](../F03Advanced/lib/ch03_local_storage/ch03-01_shared_preferences.dart), [파일 입출력](../F03Advanced/lib/ch03_local_storage/ch03-02_file_io.dart), [설정 예제](../F03Advanced/lib/ch03_local_storage/ch03-03_settings_example.dart)

---

### 이미지 선택

> `image_picker`는 앨범에서 고른 사진이나 카메라로 찍은 사진을 앱으로 가져온다.

- 가져온 사진은 `XFile`로 받으며, 고르지 않고 닫으면 null이다.
- 안드로이드와 iOS 설정 파일에 카메라와 사진 접근 권한을 적어야 동작한다.

<br>

- 예제 코드: [갤러리](../F03Advanced/lib/ch04_image_media/ch04-01_image_picker_gallery.dart), [카메라](../F03Advanced/lib/ch04_image_media/ch04-02_image_picker_camera.dart), [여러 장](../F03Advanced/lib/ch04_image_media/ch04-03_image_picker_multiple.dart)

---

### HTTP 통신

> 서버와 데이터를 주고받을 때는 `http` 패키지를 쓴다.

응답이 오면 `statusCode`로 성공을 확인한 다음 내용을 꺼낸다.

```dart
final res = await http.get(Uri.parse(url));
if (res.statusCode == 200) {
  final data = jsonDecode(res.body);
}
```

<br>

| 하려는 것 | 쓰는 것 |
| --- | --- |
| 조회, 전송 | `http.get`, `http.post` |
| JSON 읽기 | `jsonDecode` |
| JSON 보내기 | `jsonEncode`와 `Content-Type: application/json` 헤더 |
| 여러 요청을 함께 기다리기 | `Future.wait` |

<br>

- 예제 코드: [GET](../F03Advanced/lib/ch05_external_packages/ch05-01_http_get.dart), [POST](../F03Advanced/lib/ch05_external_packages/ch05-02_http_post.dart), [여러 요청](../F03Advanced/lib/ch05_external_packages/ch05-03_http_multiple.dart), [고급 커리큘럼](../F03Advanced/00_ADVANCED_CURRICULUM.md) `강의 자료`
