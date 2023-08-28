# 클린 코드를 지향하는 이유

## 리액트 개발자의 과제

### 유지보수성
어플리케이션과 컴포넌트에 요구사항이 증가할수록 컴포넌트는 복잡해지고 유지보수성은 떨어질 수밖에 없다.

### 리액트에 대한 이해
리액트에 대한 이해가 떨어지는 채로 고급 개념으로 넘어가게 되면 기능을 추가하거나 버그가 발생했을 때 어떻게 해결해야 하는지 방향을 잡기 어렵다.

### 확장성
확장성은 유지보수성과도 연관이 있다. 깔끔한 코드 패턴과 현명한 설계는 소프트웨어를 확장할 수 있게 하고, 그것은 소프트웨어의 질을 결정한다.

## 그에 클린 코드가 주는 효과
깔끔한 코드 구성은 시각적인 영향 뿐만 아니라 실용적인 부분에서도 중요하다. 잘 디자인되고 잘 구성된 코드 구성은 시각적으로도 보기 좋고, 작업하며 이해하기에 쉽다.  
코드가 지저분하고 체계적이지 못하면 다양한 요소가 어떻게 결합되어 소프트웨어를 형성하는지 이해하기 어렵다. 이는 개발자에게도, 사용자에게도 혼란을 초래한다.  
따라서 코드가 클린해지면 다양한 요소 간의 관계를 확인하고, 그에 대한 이해와 필요에 따른 변경이 쉬워진다.


# 클린 코드를 작성하기 위한 팁

### 1. 단일 조건인 조건부 렌더링에서는 &&을 사용한다.
어떤 값이 true일 때 렌더링하고 false일때는 렌더링하지 않는 식의 단일 조건일 경우 삼항연산자를 사용하지 않고 && 연산자를 활용한다.

**나쁜 예시**
```
import React, { useState } from 'react'

export const ConditionalRenderingWhenTrueBad = () => {
  const [showConditionalText, setShowConditionalText] = useState(false)

  const handleClick = () =>
    setShowConditionalText(showConditionalText => !showConditionalText)

  return (
    <div>
      <button onClick={handleClick}>Toggle the text</button>
	  {/* (역주) 삼항연산자를 사용하면 null 같이 불필요한 코드가 늘어납니다. */} 
      {showConditionalText ? <p>The condition must be true!</p> : null}
    </div>
  )
}
```
**좋은 예시**
```
import React, { useState } from 'react'

export const ConditionalRenderingWhenTrueGood = () => {
  const [showConditionalText, setShowConditionalText] = useState(false)

  const handleClick = () =>
    setShowConditionalText(showConditionalText => !showConditionalText)

  return (
    <div>
      <button onClick={handleClick}>Toggle the text</button>
	  {/* (역주) 삼항연산자를 활용하면 조건별 렌더링을 더 가시적으로 표현할 수 있습니다. */}
      {showConditionalText && <p>The condition must be true!</p>}
    </div>
  )
}
```
### 2. 다중 조건인 조건부 렌더링에서는 삼항연산자를 사용한다.
어떤 값이 true일 때 A를 렌더링하고 false일 때 B를 렌더링하는 식의 다중 조건일 경우 삼항연산자를 사용한다.

**나쁜 예시**
```
import React, { useState } from 'react'

export const ConditionalRenderingBad = () => {
  const [showConditionOneText, setShowConditionOneText] = useState(false)

  const handleClick = () =>
    setShowConditionOneText(showConditionOneText => !showConditionOneText)

  return (
    <div>
      <button onClick={handleClick}>Toggle the text</button>
	{/* (역주) 이 경우 && 연산자를 활용하면 불필요하게 코드가 늘어납니다. */}
      {showConditionOneText && <p>The condition must be true!</p>}
      {!showConditionOneText && <p>The condition must be false!</p>}
    </div>
  )
}
```
**좋은 예시**
```
import React, { useState } from 'react'

export const ConditionalRenderingGood = () => {
  const [showConditionOneText, setShowConditionOneText] = useState(false)

  const handleClick = () =>
    setShowConditionOneText(showConditionOneText => !showConditionOneText)

  return (
    <div>
      <button onClick={handleClick}>Toggle the text</button>
	  {/* (역주) 삼항연산자를 활용하면 조건별 렌더링을 더 가시적으로 표현할 수 있습니다. */}
	  {showConditionOneText ? (
        <p>The condition must be true!</p>
        ) : (
        <p>The condition must be false!</p>
        )}
    </div>
  )
}
```
### 3. Boolean값을 Props로 넘길 때는 true를 생략한다.
따로 값을 할당하지 않아도 ture로 판단되는 값을 제공할 수 있는 경우, prop 값을 굳이 true로 명시할 필요는 없다.

**나쁜 예시**
```
import React from 'react'

const HungryMessage = ({ isHungry }) => (
  <span>{isHungry ? 'I am hungry' : 'I am full'}</span>
)

export const BooleanPropBad = () => (
  <div>
    <span>
      <b>This person is hungry: </b>
    </span>
	{/* (역주) isHungry의 값으로 굳이 true를 명시 */} 
    <HungryMessage isHungry={true} />
    <br />
    <span>
      <b>This person is full: </b>
    </span>
    <HungryMessage isHungry={false} />
  </div>
)
```
**좋은 예시**
```
import React from 'react'

const HungryMessage = ({ isHungry }) => (
  <span>{isHungry ? 'I am hungry' : 'I am full'}</span>
)

export const BooleanPropGood = () => (
  <div>
    <span>
      <b>This person is hungry: </b>
    </span>
	{/* (역주) isHungry의 값으로 굳이 true를 명시하지 않아도 됩니다. */}
    <HungryMessage isHungry />
    <br />
    <span>
      <b>This person is full: </b>
    </span>
    <HungryMessage isHungry={false} />
  </div>
)
```
### 4. 문자열 값을 Props로 넘길 때는 쌍따옴표를 이용한다.
문자열 값은 별도의 중괄호({})나 백틱(``) 없이 그저 쌍따옴표만을 통해서 전달할 수 있다. 

**나쁜 예시**
```
import React from 'react'

const Greeting = ({ personName }) => <p>Hi, {personName}!</p>

export const StringPropValuesBad = () => (
  <div>
	{/* (역주) 문자열 prop값을 중괄호, 백틱, 쌍따옴표, 홑따옴표로 감싸 전달한 사례 */}
    <Greeting personName={"John"} />
    <Greeting personName={'Matt'} />
    <Greeting personName={`Paul`} />
  </div>
)
```
**좋은 예시**
```
import React from 'react'

const Greeting = ({ personName }) => <p>Hi, {personName}!</p>

export const StringPropValuesGood = () => (
  <div>
  	{/* (역주) 문자열 prop값은 그저 쌍따옴표만으로도 충분히 전달할 수 있습니다. */}
    <Greeting personName="John" />
    <Greeting personName="Matt" />
    <Greeting personName="Paul" />
  </div>
)
```
### 5. 인자가 Event 객체 뿐인 이벤트 핸들러 함수는 함수명만 입력한다.
이벤트 핸들러가 Event만을 받는다면 명시할 필요가 없다.

**나쁜 예시**
```
import React, { useState } from 'react'

export const UnnecessaryAnonymousFunctionsBad = () => {
  const [inputValue, setInputValue] = useState('')

  const handleChange = e => {
    setInputValue(e.target.value)
  }

  return (
    <>
      <label htmlFor="name">Name: </label>
      {/* (역주) Event 객체 하나만 인자로 받는데 인자를 전달하는 함수형태로 작성 */}
      <input id="name" value={inputValue} onChange={e => handleChange(e)} />
    </>
  )
}
``` 
**좋은 예시**
```
import React, { useState } from 'react'

export const UnnecessaryAnonymousFunctionsGood = () => {
  const [inputValue, setInputValue] = useState('')

  const handleChange = e => {
    setInputValue(e.target.value)
  }

  return (
    <>
      <label htmlFor="name">Name: </label>
      {/* (역주) 그저 Event 객체 하나만 인자로 받는 함수는 함수명만을 입력 */}
      <input id="name" value={inputValue} onChange={handleChange} />
    </>
  )
}
```
### 6. 별도의 props가 없는 컴포넌트를 전달할 때는 컴포넌트명만을 입력한다. 
컴포넌트 (B)에 prop으로 또 다른 컴포넌트 (A)를 전달할 경우에는 전달되는 컴포넌트 (A)가 아무 props를 받지 않는다면 컴포넌트명만을 전달해도 좋다.

**나쁜 예시**
```
import React from 'react'

const CircleIcon = () => (
  <svg height="100" width="100">
    <circle cx="50" cy="50" r="40" stroke="black" stroke-width="3" fill="red" />
  </svg>
)

const ComponentThatAcceptsAnIcon = ({ IconComponent }) => (
  <div>
    <p>Below is the icon component prop I was given:</p>
    <IconComponent />
  </div>
)

export const UnnecessaryAnonymousFunctionComponentsBad = () => (
  {/* (역주) CircleIcon은 아무런 인자를 받지 않는데도 함수로 감싸서 전달 */}
  <ComponentThatAcceptsAnIcon IconComponent={() => <CircleIcon />} />
)
```
**좋은 예시**
```
import React from 'react'

const CircleIcon = () => (
  <svg height="100" width="100">
    <circle cx="50" cy="50" r="40" stroke="black" stroke-width="3" fill="red" />
  </svg>
)

const ComponentThatAcceptsAnIcon = ({ IconComponent }) => (
  <div>
    <p>Below is the icon component prop I was given:</p>
    <IconComponent />
  </div>
)

export const UnnecessaryAnonymousFunctionComponentsGood = () => (
  {/* (역주) 아무런 인자를 받지 않는 CircleIcon를 함수로 싸지 않고 컴포넌트명으로 전달 */}
  <ComponentThatAcceptsAnIcon IconComponent={CircleIcon} />
)
```
### 7. Undefined Props
undefined props는 제외된다. 만약 어떤 props가 undefined로 제공되어도 컴포넌트 작동에 문제가 없다면, props 값으로 undefined가 전달된다는 것에 대한 대비책을 걱정할 필요가 없다. 

**나쁜 예시**
```
import React from 'react'

const ButtonOne = ({ handleClick }) => (
  <button onClick={handleClick || undefined}>Click me</button>
)

const ButtonTwo = ({ handleClick }) => {
  const noop = () => {}

  return <button onClick={handleClick || noop}>Click me</button>
}

export const UndefinedPropsBad = () => (
  <div>
    <ButtonOne />
    <ButtonOne handleClick={() => alert('Clicked!')} />
    <ButtonTwo />
    <ButtonTwo handleClick={() => alert('Clicked!')} />
  </div>
)
```
**좋은 예시**
```
import React from 'react'

const ButtonOne = ({ handleClick }) => (
  <button onClick={handleClick}>Click me</button>
)

export const UndefinedPropsGood = () => (
  <div>
    <ButtonOne />
    <ButtonOne handleClick={() => alert('Clicked!')} />
  </div>
)
```
### 8. 이전 상태에 의존하는 상태를 갱신할 때는 updater 함수를 전달한다.
만약 새로운 상태가 이전의 상태 값에 의존하면, 이전 state 값을 이용한 함수(updater 함수)를 전달해야 한다. React상태 갱신은 일괄적으로 이루어지므로 이런 식으로 갱신하지 않으면 예상치 못한 결과를 초래할 수 있다.  
[관련 react 공식문서](https://ko.reactjs.org/docs/faq-state.html)

**나쁜 예시**
```
import React, { useState } from 'react'

export const PreviousStateBad = () => {
  const [isDisabled, setIsDisabled] = useState(false)
  
  // (역주) 이전 값에 의존하는 상태갱신 함수에 갱신결과값만을 전달하면
  const toggleButton = () => setIsDisabled(!isDisabled)
  
  // (역주) 이 함수의 결과가 정상적으로 작동하지 않음을 알 수 있습니다.
  const toggleButton2Times = () => {
    for (let i = 0; i < 2; i++) {
      toggleButton()
    }
  }

  return (
    <div>
      <button disabled={isDisabled}>
        I'm {isDisabled ? 'disabled' : 'enabled'}
      </button>
      <button onClick={toggleButton}>Toggle button state</button>
      <button onClick={toggleButton2Times}>Toggle button state 2 times</button>
    </div>
  )
}
```
**좋은 예시**
```
import React, { useState } from 'react'

export const PreviousStateGood = () => {
  const [isDisabled, setIsDisabled] = useState(false)

  // (역주) 상태갱신 함수의 인자로 이전 값을 인자로 하는 updater 함수를 전달하면
  const toggleButton = () => setIsDisabled(isDisabled => !isDisabled)

  // (역주) 아래 함수가 의도한대로 동작함을 알 수 있습니다.
  const toggleButton2Times = () => {
    for (let i = 0; i < 2; i++) {
      toggleButton()
    }
  }

  return (
    <div>
      <button disabled={isDisabled}>
        I'm {isDisabled ? 'disabled' : 'enabled'}
      </button>
      <button onClick={toggleButton}>Toggle button state</button>
      <button onClick={toggleButton2Times}>Toggle button state 2 times</button>
    </div>
  )
}
```


## 참고 문서
[React Clean Code](https://betterprogramming.pub/8-ways-to-write-clean-react-code-610c502ccf39)  
[리액트 모범 사례](https://www.freecodecamp.org/korean/news/best-practices-for-react/)
