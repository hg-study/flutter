# Flutter UI

- [위젯 기초](#위젯-기초)
- [레이아웃 위젯](#레이아웃-위젯)
- [기본 UI 위젯](#기본-ui-위젯)
- [리스트와 그리드](#리스트와-그리드)
- [네비게이션](#네비게이션)
- [폼과 입력](#폼과-입력)
- [테마와 스타일링](#테마와-스타일링)
- [고급 레이아웃](#고급-레이아웃)

<br>

---

### 위젯 기초

> Flutter의 화면은 위젯 안에 위젯을 넣어 가며 만든다.

| 구분 | StatelessWidget | StatefulWidget |
| --- | --- | --- |
| 내용 | 바뀌지 않음 | 누르거나 입력하면 바뀜 |
| 상태 | 없음 | `State`에 보관 |
| 갱신 | 부모가 다시 만들 때 | `setState` 호출 |
| 예 | 제목, 아이콘 | 카운터, 입력창 |

<br>

값을 `setState` 안에서 바꿔야 `build`가 다시 실행되어 화면에 반영된다.

```dart
setState(() {
  count++;
});
```

<br>

> `build`는 자주 실행되므로 오래 걸리는 작업을 넣지 않는다.

<br>

- 예제 코드: [Stateless](../F02Ui/lib/ch01_widget_basics/ch01-01_stateless_widget.dart), [카운터](../F02Ui/lib/ch01_widget_basics/ch01-02_stateful_widget_counter.dart), [위젯 트리](../F02Ui/lib/ch01_widget_basics/ch01-04_widget_tree_build.dart)

---

### 레이아웃 위젯

> 레이아웃 위젯은 다른 위젯의 위치와 크기를 정한다.

| 위젯 | 하는 일 |
| --- | --- |
| `Row` | 가로로 나열 |
| `Column` | 세로로 나열 |
| `Stack`, `Positioned` | 겹쳐 놓고 위치 지정 |
| `Container`, `Padding` | 크기, 여백, 꾸밈 |
| `Expanded`, `Flexible` | 남은 공간을 비율로 나눔 |
| `SizedBox` | 고정 크기, 간격 |
| `Center` | 가운데 배치 |

<br>

`Row`와 `Column`은 방향에 따라 정렬 속성이 가리키는 축이 다르다.

| 정렬 속성 | `Row` | `Column` |
| --- | --- | --- |
| `mainAxisAlignment` | 가로 | 세로 |
| `crossAxisAlignment` | 세로 | 가로 |

<br>

- 예제 코드: [Row, Column](../F02Ui/lib/ch02_layout_widgets/ch02-02_row_column.dart), [Stack](../F02Ui/lib/ch02_layout_widgets/ch02-03_stack.dart), [Expanded](../F02Ui/lib/ch02_layout_widgets/ch02-04_expanded_flexible.dart)

---

### 기본 UI 위젯

> 글자, 그림, 버튼처럼 화면에 직접 보이는 위젯들이다.

| 위젯 | 하는 일 |
| --- | --- |
| `Text` | 글자, 모양은 `style`에서 지정 |
| `Icon` | 내장 아이콘 |
| `Image` | 인터넷 주소나 앱에 넣은 파일의 그림 |
| `ElevatedButton` | 배경이 있는 버튼 |
| `TextButton` | 글자만 있는 버튼 |
| `OutlinedButton` | 테두리 버튼 |
| `IconButton` | 아이콘 버튼 |
| `FloatingActionButton` | 화면의 주요 동작을 맡는 떠 있는 버튼 |

<br>

> 버튼의 `onPressed`에 null을 넣으면 비활성화된다.

<br>

- 예제 코드: [Text](../F02Ui/lib/ch03_basic_ui_widgets/ch03-01_text.dart), [버튼](../F02Ui/lib/ch03_basic_ui_widgets/ch03-04_button.dart), [이미지](../F02Ui/lib/ch03_basic_ui_widgets/ch03-03_image.dart)

---

### 리스트와 그리드

> 항목이 많아 화면을 넘겨 가며 보는 목록을 만드는 위젯들이다.

| 위젯 | 쓰는 경우 |
| --- | --- |
| `ListView` | 스크롤 목록 |
| `ListView.builder` | 항목이 많을 때, 보이는 것만 생성 |
| `ListView.separated` | 항목 사이에 구분선 |
| `GridView` | 바둑판 배치 |
| `Card` | 관련 정보를 카드로 묶음 |

<br>

- 예제 코드: [ListView.builder](../F02Ui/lib/ch04_list_grid/ch04-02_listview_builder.dart), [GridView](../F02Ui/lib/ch04_list_grid/ch04-04_gridview.dart), [Card](../F02Ui/lib/ch04_list_grid/ch04-05_card_basic.dart)

---

### 네비게이션

> 새 화면을 지금 화면 위에 쌓고, 뒤로 갈 때 맨 위 화면을 걷어 내며 이동한다.

| 방법 | 코드 |
| --- | --- |
| 이동 | `Navigator.push(context, MaterialPageRoute(builder: ...))` |
| 뒤로 | `Navigator.pop(context, 결과)` |
| 이름으로 이동 | `Navigator.pushNamed(context, '/home')` |

<br>

- 이름으로 이동하려면 `routes`에 화면 이름을 먼저 등록한다.
- 다음 화면에 데이터를 보낼 때는 생성자에 넣거나 `arguments`로 넘긴다.
- 이전 화면에 돌려줄 값은 `pop`에 넣는다.
- 자주 오가는 화면은 하단의 `BottomNavigationBar`나 옆에서 열리는 `Drawer`에 둔다.

<br>

- 예제 코드: [push](../F02Ui/lib/ch05_navigation/ch05-01_navigator_push.dart), [이름 있는 라우트](../F02Ui/lib/ch05_navigation/ch05-02_named_routes.dart), [데이터 전달](../F02Ui/lib/ch05_navigation/ch05-03_data_passing.dart), [하단 탭](../F02Ui/lib/ch05_navigation/ch05-05_bottom_navigation.dart)

---

### 폼과 입력

> 입력칸은 `TextField`로 만들고, 입력한 내용은 `TextEditingController`에서 읽는다.

| 하려는 것 | 쓰는 것 |
| --- | --- |
| 글자가 바뀔 때 처리 | `onChanged` |
| 여러 칸 묶기 | `Form`, `TextFormField` |
| 칸별 검사 규칙 | `validator` |
| 한꺼번에 검사 | `formKey.currentState!.validate()` |
| 고르는 입력 | `Checkbox`, `Switch`, `Radio`, `Slider`, `DropdownButton` |

<br>

> 컨트롤러는 `dispose()`에서 정리한다.

<br>

- 예제 코드: [TextField](../F02Ui/lib/ch06_form_input/ch06-01_textfield.dart), [TextFormField](../F02Ui/lib/ch06_form_input/ch06-02_textformfield.dart), [드롭다운](../F02Ui/lib/ch06_form_input/ch06-05_dropdown.dart)

---

### 테마와 스타일링

> 앱 전체의 색과 글꼴은 `MaterialApp`의 `theme`에서 한 번에 정한다.

| 대상 | 쓰는 것 |
| --- | --- |
| 기준색으로 색 구성 만들기 | `ColorScheme.fromSeed` |
| 화면에서 테마 꺼내기 | `Theme.of(context)` |
| 글자 꾸미기 | `TextStyle` |
| 상자 배경, 테두리, 모서리, 그림자 | `BoxDecoration` |

<br>

- 예제 코드: [ColorScheme](../F02Ui/lib/ch07_theme_styling/ch07-01_colorscheme.dart), [TextStyle](../F02Ui/lib/ch07_theme_styling/ch07-02_textstyle.dart), [BoxDecoration](../F02Ui/lib/ch07_theme_styling/ch07-03_boxdecoration.dart)

---

### 고급 레이아웃

> 화면 크기가 달라도 깨지지 않게 배치할 때 쓰는 위젯들이다.

| 위젯 | 하는 일 |
| --- | --- |
| `Wrap` | 공간이 모자라면 다음 줄로 넘김 |
| `AspectRatio` | 가로세로 비율 유지 |
| `SafeArea` | 노치와 상태 표시줄을 피해 배치 |
| `LayoutBuilder` | 쓸 수 있는 크기에 따라 다른 화면 구성 |

<br>

- 예제 코드: [Wrap](../F02Ui/lib/ch08_advanced_layout/ch08-01_wrap.dart), [LayoutBuilder](../F02Ui/lib/ch08_advanced_layout/ch08-04_layoutbuilder.dart), [UI 커리큘럼](../F02Ui/00_FLUTTER_UI_CURRICULUM.md) `강의 자료`
