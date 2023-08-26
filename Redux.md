# Redux
***
### Redux란
- 상태 관리 라이브러
***
## 용어 정리

-   `store`: 데이터 묶음
-   `state`: 데이터
-   `action`:  `state`를 어떻게 바꿀지에 대한 행동
-   `dispatch`:  `action`을 실행(함수)
-   `middleware`:  `ditpatch`와  `reducer`  사이에 껴서
-   `reducer`: 새로운 객체를 만들어서  `state`를 대체(덮어쓰기)
***
## 리덕스 Flow

![data_flow](https://user-images.githubusercontent.com/78977003/229394300-a67075fd-3347-4ed7-b293-9af5640a9446.jpg)

![hqdefault](https://user-images.githubusercontent.com/78977003/229400749-31fb3c3d-3d44-4421-8f59-f57ba9a887f2.jpg)

1.  하나의 중앙 데이터 store를 갖습니다. (데이터는 state(상태)를 말합니다.)
2.  상태값을 바뀔 때마다 데이터들의 state 값을 수정해줄 reducer 함수를 만듭니다.
3.  dispatch를 사용하여 reducer에게 state 값을 수정하라고(action 값을 전달) 요청합니다.
4.  reducer가 state값을 수정하면, subscribe를 사용하여 수정된 부분을 UI에 업로드합니다.
***
## store 만들기

-   앱의 상태를 보관하는 Redux 저장소를 만듭니다.
-   스토어에는 저장하고 싶은 사용자의 상태를 저장
-   한 개의 프로젝트 당 하나의 store만 가질 수 있습니다.
-   API로는 {subscribe, dispatch, getState }가 있습니다.

const { createStore } = require('redux') // CommonJS
import { createStore } from 'redux' // ES6

const store = createStore(reducer, initialState)
***
## initialState 지정

const initialState = {
  compA: 'a',
  compB: 12,
  compC: null,
};

## [](https://github.com/sasha1107/TIL/wiki/Redux#action-creator)action creator

-   action은 객체이다.
-   상태를 바로 변경하는 대신, action이라 불리는 평범한 객체를 통해 일어날 변경을 명시한다. 그리고 각각의 액션이 전체 애플리케이션의 상태를 어떻게 변경할지 결정하는 특별한 함수인  **reducer**를 작성한다.
-   함수 자체가 액션이 아니라 액션들을 동적으로 만들어내는 액션 크리에이터

const changeCompA = (data) => {
  return { // action
    type: 'CHANGE_COMP_A',
    data,
  };
};

## [](https://github.com/sasha1107/TIL/wiki/Redux#reducer)reducer

-   state는 reducer를 통해서만 값을 처리할 수 있다.
-   reducer는 전달된 액션(action)과 이전 state값을 가지고 어떻게 값을 처리해줘야할지 결정한다.
-   실제 값의 변경이 일어나서 reducer가 호출되면 액션(action)에 따라서 값이 바뀌게 되고 새로운 state값을 반환한다.

const reducer = (prevState, action) => { // 새로운 state 만들어주기
  switch (action.type) {
    case 'CHANGE_COMP_A':
      return {
        ...prevState,
        compA: action.data,
      };
    case 'CHANGE_COMP_B':
      return {
        ...prevState,
        compB: action.data,
      };
    case 'CHANGE_COMP_C':
      return {
        ...prevState,
        compC: action.data,
      };
    default:
      return prevState;
  }
};

## [](https://github.com/sasha1107/TIL/wiki/Redux#subscribe)subscribe

-   새로운 데이터가 생성될 때마다 화면을 갱신하는 것입니다.
-   `subscribe`  함수는 액션에 의해 상태가 업데이트 될 때마다 실행됩니다.
-   react-redux안에 내장되어 있어 react 프로젝트에서는 딱히 쓸일이 없음

전체 코드실습 코드

## [](https://github.com/sasha1107/TIL/wiki/Redux#-%ED%8F%B4%EB%8D%94-%EA%B5%AC%EC%A1%B0-%EC%9E%A1%EA%B8%B0)📁 폴더 구조 잡기

-   일반적으로

```
src
├── action.js
├── reducer.js
└── store.js

```

-   action, reducer가 많아지면

```
src
├── actions
│   ├── action1.js
│   └── action2.js
├── reducers
│   ├── reducer1.js
│   └── reducer2.js
└── store.js

```

## [](https://github.com/sasha1107/TIL/wiki/Redux#combinereducer-reducer-%EC%AA%BC%EA%B0%9C%EA%B8%B0)combineReducer (reducer 쪼개기)

-   reducer가 길어질 때 reducer를 쪼개기 위해 redux에서 제공해줌
    
-   postReducer.js
    
    const initialState = [];
    
    export const postReducer = (prevState = initialState, action) => { // 새로운 state 만들어주기
        switch (action.type) {
            case 'ADD_POST':
            return [...prevState, action.data];
            default:
            return prevState;
        }
    };
    
-   userReducer.js
    
    const initialState = {
    isLoggingIn: false,
    data: null,
    };
    
    const userReducer = (prevState = initialState, action) => { // 새로운 state 만들어주기
        switch (action.type) {
            case 'LOG_IN':
            return {
                ...prevState,
                data: action.data,
            };
            case 'LOG_OUT':
            return {
                ...prevState,
                data: null,
            };
            default:
            return prevState;
        }
    };
    
-   index.js
    
    import { combineReducers } from 'redux'
    import { userReducer } from "./userReducer"
    import { postReducer } from "./postReducer"
    
    export const rootReducer = combineReducers({
        user: userReducer,
        posts: postReducer,
    })