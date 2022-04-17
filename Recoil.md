# 왜 Recoil인가?
Redux : 사용하기에는 너무 복잡하다.<br>
Context API : 반복적이고 복잡한 업데이트에 사용할 경우 비효율적(locale, theme 와 같은 낮은 빈도의 업데이트에 사용가능)<br>
* 치명적으로 새로운 이미지에 Context Provider를 추가하여 컴포넌트 트리를 다시 구성하고 전체 서브 트리를 다시 마운트 해야함<br>
<br>
Recoil : 러닝커브가 낮다.<br>
어플리케이션을 RecoilRoot로 감싸고, 데이터를 atom이라는 단위로 선언하여 useState를 useRecoilState로 대체하기.<br>
컴포넌트가 사용하는 데이터 조각만 사용할 수 있고, 계산된 selector를 선언할 수 있으며, 비동기 데이터 흐름을 위한 내장 솔루션까지 제공.<br>
동적 키로 atom을 만들고, selector에 인자를 보내는 등 모두 간단하게 할 수 있다.<br>
단점으로는 자료형이 쉽게 바뀔 수 있기에 주의해서 사용이 요해진다.<br>
<br>

# 0. Recoil 설치
```
npm install recoil
yarn add recoil
```

# 1. Recoil 기본
## 선언 함수 : Atom
먼저 Recoil을 사용한다는 점, 그리고 다른 Recoil가 구분되는 자료라는 것을 알려줄 필요가 있다.<br>
그래서 아래와 같이 유일한 키값을 가진 atom 변수를 하나 외부 파일에 선언해준다.<br>
<br>

```js
// src/store/name.js
import {atom} from 'recoil'

export const nameState = atom({
  key: 'nameState', // unique ID
  default: 'Jane Doe' // default value
});
```

![image](https://user-images.githubusercontent.com/19462774/162722604-143a40f7-733c-4c59-b598-69e98a89b7dd.png)

대충 위와같이 폴더를 새로 파서 파일 하나에 선언만 해놓자<br>
key는 다른 recoil atom과 구분될 수 있는 ID이기때문에 필수이다.<br>
default값은 무슨 일이 있어도 일단 선언해주자. 안그러면 에러문구가 나온다.<br>
default의 자료형은 자신이 원하는 자료형으로 하면 되지만 추후에 얼마든지 변경될 수 있다.<br>
Recoil은 기존 데이터 형태를 바꾸는 것에 대해 방지를 안해준다. 그렇기 때문에 사용을 매우 신중하게 해야만 한다.<br>
<br>

## 전역처리 : RecoilRoot
```js
// app.js
import React from 'react';
import {
  RecoilRoot,
  atom,
  selector,
  useRecoilState,
  useRecoilValue,
} from 'recoil';  

function App() {
  return (
    <RecoilRoot>    // 이렇게 감싸주어야한다.
      <CharacterCounter />
    </RecoilRoot>
  );
}
```

위와같이 최상단에 RecoilRoot를 작성해주면 언제 어디에서든 Recoil을 호출할 수 있다.<br>
<br>

## 정의 함수 : useRecoilState, useRecoilValue, useSetRecoilState
- useRecoilState — value와 setter 모두 가져온다. atom의 값을 구독하여 업데이트할 수 있는 hook. useState와 동일한 방식으로 사용할 수 있다.
- useRecoilValue — value만 가져온다. setter 함수 없이 atom의 값을 반환만 한다.
- useSetRecoilState — setter 함수만 반환한다.

```js
import {nameState} from './someplace'
// useRecoilState
// 아래와 같이 파일 어딘가에서 useRecoilState로 nameState를 정의해주면 이후부터 언제어디에서든 사용이 가능해진다.
const NameInput = () => {
  const [name, setName] = useRecoilState(nameState);
  const onChange = (event) => {
   setName(event.target.value);
  };
  return <>
   <input type="text" value={name} onChange={onChange} />
   <div>Name: {name}</div>
  </>;
}

// useRecoilValue
// value만 가져오는 함수
const SomeOtherComponentWithName = () => {
  const name = useRecoilValue(nameState);
  return <div>{name}</div>;
}

// useSetRecoilState  
// setter 함수만 가져오는 함수
const SomeOtherComponentThatSetsName = () => {
  const setName = useSetRecoilState(nameState);
  return <button onClick={() => setName('Jon Doe')}>Set Name</button>;
}
```

<br>
![image](https://user-images.githubusercontent.com/19462774/162724335-647b16ec-9f63-4876-ae92-8527c7d7b1da.png)
<br>
![image](https://user-images.githubusercontent.com/19462774/162724355-63fb2417-4fe2-4d6a-85e0-ba3b5ad072da.png)

<br>
위와같이 데이터를 전역 상태로 저장한 것을 확인할 수 있다.<br>
<br>
사실 여기까지만 알아도 충분하다.<br>
하지만 전역상태를 조금더 다이나믹하게 요리하기 위해 아래와 같은 방법을 사용할 수 있다.<br>
<br>

# 2. Recoil 응용
## 두 atom간의 연산 : selector
selector을 이용해서 두 atom간의 연산을 통한 새로운 atom을 만들 수도 있다.<br>
<br>

```js
// 동물 목록 상태
const animalsState = atom({
  key: 'animalsState',
  default: [{
    name: 'Rexy',
    type: 'Dog'
  }, {
    name: 'Oscar',
    type: 'Cat'
  }],
});
// 필터링 동물 상태
const animalFilterState = atom({
 key: 'animalFilterState',
 default: 'dog',
});
// 파생된 동물 필터링 목록
const filteredAnimalsState = selector({
 key: 'animalListState',
 get: ({get}) => {
   const filter = get(animalFilterState);
   const animals = get(animalsState);
   
   return animals.filter(animal => animal.type === filter);
 }
});
// 필터링된 동물 목록을 사용하는 컴포넌트
const Animals = () => {
  const animals = useRecoilValue(filteredAnimalsState);
  return animals.map(animal => (<div>{ animal.name }, { animal.type    }</div>));
}
```
<br>

# atom 에 매개변수 받기 : atomFamily
```js
// atom
const itemWithId = memoize(id => atom({
  key: `item-${id}`,
  default: ...
}))

// atomFamily
const itemWithId = atomFamily({
  key: 'item',
  default: ...
});

export const imageState = atomFamily({
  key: "imageState",
  default: id => getImage(id)
});
```
위의 두개는 같은 것이다.<br>
<br>
atom과 atomFamily의 차이점은 atomFamily는 내부적으로 memoization을 할 것이기 때문에, 각 인스턴스마다 고유한 키를 만들 필요가 없다. 즉 코드의 memoize와 같이 key: `item-${id}` 부분이 없어도 된다.<br>
<br>

---
참고자료 : https://ui.toast.com/weekly-pick/ko_20200616
https://recoiljs.org/docs/introduction/getting-started/
