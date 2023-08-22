## 문장의 종료
**한 줄에 하나의 문장만 허용하며, 문장 종료 시에는 반드시 세미콜론(;)을 사용한다.**
## 명명 규칙
- **파일 이름: 파스칼 형식의 이름을 사용한다. E.g., ReservationCard.js.**

- **참조 값 이름: 인스턴스는 카멜 형식으로, 리엑트 컴포넌트는 파스칼 형식의 이름을 사용한다. eslint: react/js-pascal-case**

- **확장자: 리엑트 컴포넌트 파일에는 .js 확장자를 사용한다.**

- **예약어를 사용하지 않는다.**
```
// Bad
let class;
let enum;
let extends;
let super;
let const;
let export;
let import;
```
## URL, HTML 같은 범용적인 대문자 약어는 대문자 그대로 사용한다.
```
parseHTML
parseXML
```
## 리엑트 컴포넌트의 내부 메소드를 위해 언더바 문자를 사용하면 안 된다.
```
// bad
React.createClass({
  _onClickSubmit() {
    // do stuff
  },
  // other stuff
});

// good
class extends React.Component {
  onClickSubmit() {
    // do stuff
  }
  // other stuff
}
```
## 선언과 할당
### 변수
**값이 변하지 않는 변수는 const를, 값이 변하는 변수는 let을 사용하여 선언한다. var는 절대로 사용하지 않도록 한다.**    

const를 우선하여 선언하면 "이 변수는 결코 재 할당되지 않습니다"라고 알려줌으로써 코드를 읽기 쉽게 하여 유지보수에 도움이 된다. let은 블록 범위로 할당되기 때문에 다른 많은 프로그래밍 언어에서와 같은 규칙으로 적용되어 실수를 피하는데 도움이 된다.

## 자기 참조 할당은 하지 않는다.

자기 참조는 효과가 없으며, 불완전한 리팩터링으로 인한 오류일 수 있다.

```
// Bad
foo = foo;

[a, b] = [a, b];

[a, ...b] = [x, ...b];

({a, b} = {a, x});

// Good
foo = bar;

let foo = foo;

[foo = 1] = [foo];
```
## 파일당 하나의 컴포넌트 파일만 포함한다.
예외로 다수의 Stateless, or Pure, Components 들은 파일에 존재해도 된다. eslint: react/no-multi-comp.


