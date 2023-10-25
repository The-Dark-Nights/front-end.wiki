리덕스 툴킷이란?
리덕스 툴킷이란 리덕스의 불편한 점을 보안하기 위해서 나온 개발도구입니다.

리덕스 툴킷 사용법
간단한 프로젝트가 가능한 필수적인 문법소개후 간단한 예제로 마치겠습니다!
리덕스 설치 : npm install @reduxjs/toolkit

createSlice
store에 저장할 작은 slice조각을 만들어 주는 api입니다.
문자열로 된 슬라이스 이름,초기값,상태 변화를 정의한 리듀서로 이루어져있습니다.

추가로 본래 리덕스에서 작성해야 했던 액션타입과 액션함수는
앞서 작성한 슬라이스 이름, 초기값을 바탕으로 createSlice api안에서 자동으로 생성해줍니다.

configureStore
작은 slice들을 하나의 store에 넣어주는 api입니다.
기본적으로 Redux미들웨어를 추가기능 , redux-thunk , redux devtool등이 내장되어 있습니다.
필수적으로 slice들의 reducer가 들어가야합니다.