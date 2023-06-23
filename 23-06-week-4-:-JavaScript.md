## 발표 내용

> 스터디 날짜: 6월 23일 (금)


[@seo0h](https://github.com/seo0h) : [TS Generics](https://www.notion.so/9e6ce939727148dfaf5b9384791a1270?pvs=4) <br/>
[@sion](https://www.notion.so/yoosion030/3e736fb1816c48d59fd65c7ede3a6445?pvs=4) : []()

[@shinpanda](https://github.com/shinpanda) [@Suwan](https://github.com/skdoqj)

---

## 제네릭이란?
제네릭은 재사용 가능한 컴포넌트를 구축하기 위한 방법입니다.

C#과 Java에서 채택하여 사용하던 방식으로, 이는 다양한 타입에서 작동하는 여러 컴포넌트를 작성할 수 있습니다.

### 제네릭

```tsx
function echoWithGenerics<Type>(arg: Type) {
	console.log(arg);
	return arg;
}

function echoWithAny(arg: any) {
	console.log(arg);
	return arg;
}
```
위의 함수 `echo`는 들어온 인자를 로그에 찍고 return 하는 함수입니다. `echoWithGenerics` 과 `echoWithAny` 는 무엇이 다를까요?

`echoWithGenerics` 는 받은 인자에 따라 return값을 예측할 수 있는 반면, `echoWithAny` 는 그렇지 못합니다. 이런식으로 타입스크립트의 제네릭은 코드를 예측 가능하게 해줍니다. 

```tsx
function echo<Type>(arg: Type) {
	console.log(arg);
	return arg;
}

// using
echo<string>('hello');
echo<number>(0);

// 타입 추론
echo('hello'); 
echo(0);
```

제네릭을 명시해서 사용하거나, 타입 추론을 이용해 사용할 수 있습니다.

### 제네릭 인터페이스

```tsx
interface EchoMoreStrict<T> {
	(arg: T): T;
}

interface EchoLessStrict{
	<T>(arg: T): T;
}
```

위의 두 인터페이스는 같은 의미입니다. 그러나 `EchoMoreStrict` 식으로 작성한 코드가 타입을 좀 더 강조한 버전입니다.

해당 인터페이스가 적용 된 객체를 사용 시, 제네릭 타입 명시를 강제하기 때문입니다.

### 제네릭 제약 조건

```powershell
function getProperty<T, O extends keyof T>(obj: T, key: O) {
	return obj[key];
}

let obj = { a: 1, b: 2, c: 3 };

getProperty(obj, 'a');
getProperty(obj, 'z'); // error!
```

제네릭의 특징을 알면, 위와 같이 제약조건을 걸어 사용할 수 있습니다. `getProperty` 함수는 오브젝트와 키를 받아 `obj[key]` 의 값을 return하는 함수입니다.

vscode상에서 `getProperty`의 두번째 인자를 입력 시 타입 추론에 따라 자동완성이 제공됩니다.

따라서 이런 타입스크립트의 타입 제약과 제네릭을 활용해 예기치 못한 에러를 방지할 수 있습니다.

---
