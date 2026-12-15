## Flutter

### 목차

- [Flutter Init](#flutter-init)
- [Dart Basic](#dart-basic)
- [Flutter UI](#flutter-ui)
- [Flutter Advanced](#flutter-advanced)
- [Flutter Auth App](#flutter-auth-app)

<br>

---

### Flutter 시작과 프로젝트 구조
- [Flutter Init 이론](./Theory/01FlutterInit.md)
    - [main.dart](./F00Init/lib/main.dart)
    - [pubspec.yaml](./F00Init/pubspec.yaml)
    - [프로젝트 구조 문서](./F00Init/01_PROJECT_STRUCTURE.md) `강의 자료`
    - [APK 빌드 문서](./F00Init/02_FLUTTER_APK_BUILD.md) `강의 자료`
    - [iOS 빌드 문서](./F00Init/03_FLUTTER_IOS_BUILD.md) `강의 자료`

### Dart 기초
- [Dart Basic 이론](./Theory/02DartBasic.md)
    - [01 기본 문법](./F01DartBasic/lib/ch01_basic_syntax/main.dart)
    - [02 제어문](./F01DartBasic/lib/ch02_control_flow/main.dart)
    - [03 컬렉션](./F01DartBasic/lib/ch03_collections/main.dart)
    - [04 Null Safety](./F01DartBasic/lib/ch04_null_safety/main.dart)
    - [05 클래스와 객체](./F01DartBasic/lib/ch05_classes_objects/main.dart)
    - [06 제네릭](./F01DartBasic/lib/ch06_generics/main.dart)
    - [07 비동기](./F01DartBasic/lib/ch07_async/main.dart)
    - [08 함수형 프로그래밍](./F01DartBasic/lib/ch08_functional/main.dart)
    - [Dart 기초 문서](./F01DartBasic/00_DART_BASICS.md) `강의 자료`

### 위젯으로 UI 만들기
- [Flutter UI 이론](./Theory/03FlutterUi.md)
    - [Stateless](./F02Ui/lib/ch01_widget_basics/ch01-01_stateless_widget.dart)
    - [카운터](./F02Ui/lib/ch01_widget_basics/ch01-02_stateful_widget_counter.dart)
    - [위젯 트리](./F02Ui/lib/ch01_widget_basics/ch01-04_widget_tree_build.dart)
    - [Row, Column](./F02Ui/lib/ch02_layout_widgets/ch02-02_row_column.dart)
    - [Stack](./F02Ui/lib/ch02_layout_widgets/ch02-03_stack.dart)
    - [Expanded](./F02Ui/lib/ch02_layout_widgets/ch02-04_expanded_flexible.dart)
    - [Text](./F02Ui/lib/ch03_basic_ui_widgets/ch03-01_text.dart)
    - [버튼](./F02Ui/lib/ch03_basic_ui_widgets/ch03-04_button.dart)
    - [이미지](./F02Ui/lib/ch03_basic_ui_widgets/ch03-03_image.dart)
    - [ListView.builder](./F02Ui/lib/ch04_list_grid/ch04-02_listview_builder.dart)
    - [GridView](./F02Ui/lib/ch04_list_grid/ch04-04_gridview.dart)
    - [Card](./F02Ui/lib/ch04_list_grid/ch04-05_card_basic.dart)
    - [push](./F02Ui/lib/ch05_navigation/ch05-01_navigator_push.dart)
    - [이름 있는 라우트](./F02Ui/lib/ch05_navigation/ch05-02_named_routes.dart)
    - [데이터 전달](./F02Ui/lib/ch05_navigation/ch05-03_data_passing.dart)
    - [하단 탭](./F02Ui/lib/ch05_navigation/ch05-05_bottom_navigation.dart)
    - [TextField](./F02Ui/lib/ch06_form_input/ch06-01_textfield.dart)
    - [TextFormField](./F02Ui/lib/ch06_form_input/ch06-02_textformfield.dart)
    - [드롭다운](./F02Ui/lib/ch06_form_input/ch06-05_dropdown.dart)
    - [ColorScheme](./F02Ui/lib/ch07_theme_styling/ch07-01_colorscheme.dart)
    - [TextStyle](./F02Ui/lib/ch07_theme_styling/ch07-02_textstyle.dart)
    - [BoxDecoration](./F02Ui/lib/ch07_theme_styling/ch07-03_boxdecoration.dart)
    - [Wrap](./F02Ui/lib/ch08_advanced_layout/ch08-01_wrap.dart)
    - [LayoutBuilder](./F02Ui/lib/ch08_advanced_layout/ch08-04_layoutbuilder.dart)
    - [UI 커리큘럼](./F02Ui/00_FLUTTER_UI_CURRICULUM.md) `강의 자료`

### 상태 관리, 비동기, HTTP
- [Flutter Advanced 이론](./Theory/04FlutterAdvanced.md)
    - [기본](./F03Advanced/lib/ch01_state_management/ch01-01_provider_basic.dart)
    - [여러 Provider](./F03Advanced/lib/ch01_state_management/ch01-02_provider_multiple.dart)
    - [할 일 예제](./F03Advanced/lib/ch01_state_management/ch01-04_todo_example.dart)
    - [FutureBuilder](./F03Advanced/lib/ch02_async_handling/ch02-01_futurebuilder_basic.dart)
    - [상태별 처리](./F03Advanced/lib/ch02_async_handling/ch02-02_futurebuilder_states.dart)
    - [StreamBuilder](./F03Advanced/lib/ch02_async_handling/ch02-03_streambuilder_basic.dart)
    - [Timer](./F03Advanced/lib/ch02_async_handling/ch02-04_timer_example.dart)
    - [shared_preferences](./F03Advanced/lib/ch03_local_storage/ch03-01_shared_preferences.dart)
    - [파일 입출력](./F03Advanced/lib/ch03_local_storage/ch03-02_file_io.dart)
    - [설정 예제](./F03Advanced/lib/ch03_local_storage/ch03-03_settings_example.dart)
    - [갤러리](./F03Advanced/lib/ch04_image_media/ch04-01_image_picker_gallery.dart)
    - [카메라](./F03Advanced/lib/ch04_image_media/ch04-02_image_picker_camera.dart)
    - [여러 장](./F03Advanced/lib/ch04_image_media/ch04-03_image_picker_multiple.dart)
    - [GET](./F03Advanced/lib/ch05_external_packages/ch05-01_http_get.dart)
    - [POST](./F03Advanced/lib/ch05_external_packages/ch05-02_http_post.dart)
    - [여러 요청](./F03Advanced/lib/ch05_external_packages/ch05-03_http_multiple.dart)
    - [고급 커리큘럼](./F03Advanced/00_ADVANCED_CURRICULUM.md) `강의 자료`

### 인증 앱 만들기
- [Flutter Auth App 이론](./Theory/05FlutterAuthApp.md)
    - [Flutter 앱 가이드](./F04AuthApp/app_guide.md) `강의 자료`
    - [단계별 작업 가이드](./F04AuthApp/step_by_step_guide.md) `강의 자료`
    - [서버 설정](./F04AuthBn/src/main/resources/application.properties)
    - [api_service.dart](./F04AuthApp/lib/services/api_service.dart)
    - [IP 도우미](./F04AuthApp/lib/utils/ip_helper.dart)
    - [auth_service.dart](./F04AuthApp/lib/services/auth_service.dart)
    - [main.dart](./F04AuthApp/lib/main.dart)
    - [로그인 화면](./F04AuthApp/lib/screens/login_screen.dart)
    - [회원가입 화면](./F04AuthApp/lib/screens/join_screen.dart)
    - [홈 화면](./F04AuthApp/lib/screens/home_screen.dart)
    - [9단계 문서](./F04AuthApp/step9_apk_deploy_same_wifi_optional.md) `강의 자료`
    - [React 로그인](./F04AuthFn/src/components/Login.jsx)
