### 설치 방법
npm install react-items-carousel --save


구현방법은 비교적 간단합니다. ItemsCarousel태그 안에 반복할 아이템들을 넣어주면 됩니다. 여기서 추가로 라이브러리 옵션들을 설정해주면 됩니다. 문서에 나와있는 것들 중 몇가지에 대해 소개하겠습니다.

- infiniteLoop : boolean
default값은 false입니다. true로 설정할 경우 아래와 같이 컨텐츠가 반복되어 보여집니다.

- chevronWidth : number
default값은 0입니다. chevronWidth는 오른쪽 화살표와 왼쪽 화살표(chevrons)의 width값을 의미합니다.

- gutter : number
default값은 0입니다. gutter는 아이템 사이의 간격을 나타냅니다. 저는 반응형으로 만들어주었기 때문에 전체 크기에 따라 gutter를 다르게 설정해주었습니다. 이를 위해 useState, useEffect 훅을 사용하여 window의 resize 이벤트를 걸어주었습니다. 리턴 함수에는 해당 이벤트 리스너를 삭제해주었습니다. 이렇게하여 사용자의 화면 크기에 따라 보여지는 카드의 갯수가 달라집니다.

- disableSwipe : boolean
default값은 false입니다. disableSwipe는 chevrons 말고 카드를 스와이핑했을 때에도 넘어가게 설정하는 것을 나타냅니다.

- alwaysShowChevrons : boolean
default값은 false입니다. alwaysShowChevrons는 더이상 넘어갈 아이템이 없을 때에도 chevrons가 보이게 설정하는 것입니다.

- numberOfCards : number
default값은 3입니다. numberOfCards는 gutter와 마찬가지로 반응형에 따라 다르게 설정해주었습니다. 같은 방식이기 때문에 추가 설명은 생략하겠습니다.

- slidesToScroll : number
default값은 1입니다. slidesToScroll는 chevrons로 몇개의 카드를 넘길것인지 설정해주는 것입니다. 저는 numberOfCards와 같은 값으로 해주었습니다.

- outsideChevron : boolean
default값은 false입니다. outsideChevron는 chevron을 밖에 위치할 것인지 안에 위치할 것인지 선택하는 옵션입니다. 저는 디자인 시안대로 해주었기 때문에 true로 해주었습니다.

- showSlither : boolean
default값은 false입니다. true로 해줄경우 아래와 같이 다음 아이템의 내용이 보이게 됩니다.

- firstAndLastGutter : boolean
default값은 false입니다. true로 해줄 경우 아래와 같이 맨 처음 아이템과 마지막 아이템의 gutter이 다른 아이탬의 2배 값을 가지게 됩니다.

- activeItemIndex : int
필수 입력값입니다. 처음 active되는 item의 index를 의미합니다. 가장 첫번째 아이템이 먼저 보이게 하길 원하므로 0으로 설정해주었습니다.

- requestToChangeActive : function
필수 입력값입니다. 현재 컴포넌트 상태에 따라 activeItemIndex를 설정해주는 함수입니다.

- rightChevron, leftChevron : node
default값은 null입니다. 저는 위와 같은 왼쪽, 오른쪽 화살표 버튼으로 설정해주었습니다.

공식문서
https://github.com/kareemaly/react-items-carousel