# Dart Basic

- [변수와 타입](#변수와-타입)
- [함수](#함수)
- [제어문](#제어문)
- [컬렉션](#컬렉션)
- [Null Safety](#null-safety)
- [클래스와 객체](#클래스와-객체)
- [제네릭](#제네릭)
- [비동기 프로그래밍](#비동기-프로그래밍)
- [함수형 프로그래밍](#함수형-프로그래밍)

<br>

---

### 변수와 타입

> Dart는 변수마다 타입이 정해지는 언어이고, `var`로 선언하면 넣는 값을 보고 타입을 정해 준다.

| 키워드 | 의미 |
| --- | --- |
| `var` | 타입 추론, 이후 같은 타입만 대입 |
| `final` | 실행 중 한 번 대입 |
| `const` | 실행 전에 값이 정해지는 상수 |
| `late` | 나중에 초기화, 사용 전에 반드시 대입 |

<br>

자주 쓰는 타입은 `int`, `double`, `String`, `bool`이다.

```dart
var count = 3;
final name = '한결';
print('이름: $name, 다음 값: ${count + 1}');
```

<br>

- 예제 코드: [01 기본 문법](../F01DartBasic/lib/ch01_basic_syntax/main.dart)

---

### 함수

> 함수는 반환 타입, 이름, 매개변수 순서로 선언하며 본문이 한 줄이면 `=>`로 줄여 쓴다.

```dart
int add(int a, int b) => a + b;
String greet({required String name, int age = 20}) => '$name, $age';
```

<br>

| 매개변수 | 선언 | 호출할 때 |
| --- | --- | --- |
| 위치 | `(int a)` | 순서대로 넘김 |
| 이름 있는 | `({int a = 0})` | 이름을 적어 넘김 |
| 선택 위치 | `([int a = 0])` | 순서대로 넘기되 생략 가능 |

<br>

이름 있는 매개변수에 `required`를 붙이면 꼭 넘겨야 하고, Flutter 위젯은 대부분 이 방식을 쓴다.

---

### 제어문

> 조건에 따라 갈라지거나 같은 일을 반복할 때 쓰는 문법이다.

| 구분 | 문법 |
| --- | --- |
| 조건 | `if / else if / else`, `switch` |
| 삼항 연산자 | `조건 ? 참 : 거짓` |
| 반복 | `for`, `for-in`, `while`, `do-while` |
| 반복 빠져나가기 | `break` |
| 이번 차례 건너뛰기 | `continue` |

<br>

- 예제 코드: [02 제어문](../F01DartBasic/lib/ch02_control_flow/main.dart)

---

### 컬렉션

> 여러 값을 한 번에 담는 자료형이다.

| 컬렉션 | 선언 | 특징 |
| --- | --- | --- |
| List | `[1, 2, 3]` | 순서, 중복 허용 |
| Map | `{'a': 1}` | 키로 조회 |
| Set | `{1, 2, 3}` | 중복 제거 |

<br>

대괄호 안에서 `if`와 `for`를 바로 쓸 수 있고 `...`는 다른 목록을 펼쳐 넣는다.

```dart
final items = [
  '홈',
  if (isLogin) '내 정보',
  ...menus,
];
```

<br>

- 예제 코드: [03 컬렉션](../F01DartBasic/lib/ch03_collections/main.dart)

---

### Null Safety

> Dart의 변수에는 기본적으로 null을 넣을 수 없고, 비어 있을 수 있는 변수는 타입 뒤에 `?`를 붙인다.

| 연산자 | 의미 |
| --- | --- |
| `String?` | null 허용 타입 |
| `a?.length` | a가 null이면 null 반환 |
| `a ?? '기본'` | a가 null이면 기본값 |
| `a!` | null이 아니라고 단정, 확실할 때만 사용 |

<br>

`if (x != null)`로 확인한 블록 안에서는 null이 아닌 값으로 다룰 수 있다.

<br>

- 예제 코드: [04 Null Safety](../F01DartBasic/lib/ch04_null_safety/main.dart)

---

### 클래스와 객체

> 클래스는 데이터(필드)와 그 데이터를 다루는 함수(메서드)를 묶어 둔 설계도다.

생성자에서 `this.필드`라고 쓰면 받은 값이 필드에 바로 들어간다.

<br>

| 생성자 | 특징 |
| --- | --- |
| 이름 있는 생성자 | 만드는 방법을 이름으로 구분 |
| `const` 생성자 | 값이 바뀌지 않는 객체 |
| `factory` 생성자 | 만들어 둔 객체를 다시 반환 가능 |

<br>

| 키워드 | 의미 |
| --- | --- |
| `extends` | 상속 |
| `implements` | 정해진 모양을 직접 구현 |
| `mixin`, `with` | 기능을 가져다 붙임 |
| `abstract` | 틀만 정하는 추상 클래스 |
| `_이름` | 그 파일 안에서만 사용 |

<br>

- 예제 코드: [05 클래스와 객체](../F01DartBasic/lib/ch05_classes_objects/main.dart)

---

### 제네릭

> 제네릭은 타입 자리를 비워 두었다가 쓸 때 정하는 문법이다.

| 표현 | 의미 |
| --- | --- |
| `List<int>` | 정수만 담는 목록, 다른 타입을 넣으면 실행 전에 오류 |
| `T extends 상위타입` | 넣을 수 있는 타입을 제한 |

<br>

- 예제 코드: [06 제네릭](../F01DartBasic/lib/ch06_generics/main.dart)

---

### 비동기 프로그래밍

> 서버 요청이나 파일 읽기처럼 시간이 걸리는 작업은 결과를 나중에 받는 `Future`로 다룬다.

`async` 함수 안에서 `await`를 붙이면 결과가 온 다음에 아랫줄로 넘어간다.

```dart
Future<String> fetch() async {
  await Future.delayed(const Duration(seconds: 1));
  return '완료';
}
```

<br>

| 상황 | 쓰는 것 |
| --- | --- |
| 결과가 한 번 | `Future`, `await` |
| 결과가 여러 번 | `Stream`, `await for` 또는 `listen` |
| 실패 처리 | `try / catch` |

<br>

- 예제 코드: [07 비동기](../F01DartBasic/lib/ch07_async/main.dart)

---

### 함수형 프로그래밍

> Dart에서는 함수도 값이라서 변수에 담거나 다른 함수에 넘길 수 있다.

이름 없는 짧은 함수는 `(x) => x * 2`처럼 적어 아래 메서드에 넘긴다.

<br>

| 메서드 | 하는 일 |
| --- | --- |
| `map` | 값을 다른 모양으로 바꿈 |
| `where` | 조건에 맞는 것만 남김 |
| `reduce`, `fold` | 하나로 합침 |
| `any`, `every` | 조건 확인 |

<br>

- 예제 코드: [08 함수형 프로그래밍](../F01DartBasic/lib/ch08_functional/main.dart), [Dart 기초 문서](../F01DartBasic/00_DART_BASICS.md) `강의 자료`
