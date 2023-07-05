## 발표 내용

> 스터디 날짜: 6월 23일 (금)


[@seo0h](https://github.com/seo0h) : [TS Generics](https://www.notion.so/9e6ce939727148dfaf5b9384791a1270?pvs=4) <br/>
[@sion](https://github.com/yoosion030) : [패키지 매니저들](https://www.notion.so/yoosion030/3e736fb1816c48d59fd65c7ede3a6445?pvs=4) 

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
## 패키지 매니저 🙌

패키지 매니저란 말 그대로 프로그래밍 언어에서 사용되는 외부 패키지(라이브러리, 모듈 등)를 관리하는 도구입니다. 패키지 매니저를 사용하면 손쉽게 프로젝트에 필요한 외부 패키지를 설치, 업데이트, 삭제할 수 있습니다.

### 패키지 📦?

패키지는 라이브러리와 유사한 개념입니다. 라이브러리가 코드의 작성을 위해 사용되는 묶음이라면, 패키지는 코드의 배포를 위해 사용되는 묶음입니다.

예를들어 라이브러리는 **펜**이고, 펜으로 작성한 글을 책으로 출간할 수 있게 사용하는 **종이**들이 패키지입니다.

패키지는 다음 3가지 정보를 가지고 있는 코드의 배포 단위입니다.

- 컴파일한 소프트웨어의 바이너리
- 환경 설정
- 의존(dependency)에 관련된 정보

### 의존? dependency ?

많은 패키지들은 다른 패키지가 설치되어 있어야만 제대로 동작합니다.

- 이 경우 패키지를 제대로 동작시키기 위해 필요한 다른 패키지를 ‘dependency’라고 합니다.

만약 A라는 패키지를 설치했는데 A는 B라는 패키지를 기반으로 만들어진 거라면,
저희는 A패키지를 사용하기 위해 B 패키지를 설치해야 합니다.

- 근데 여기서 B 패키지가 또 C 패키지를 의존하고 있으면 어떡할까요?
    - C도 설치해야 합니다!

저희는 A 패키지만 사용하려고 했는데 B, C 두개의 패키지를 설치해야하는 상황이 온 것이죠. 이렇게 패키지들이 서로 너무 의존적으로 연결되어 사용자가 패키지 관리가 어려운 상황을 ‘dependency hell’이라고 합니다.

### 패키지 매니저가 하는 일

1. 패키지의 dependency 관리
2. 패키지의 모안 관리
3. 패키지 압축 해제
4. 여러 패키지를 기능에 따라 그룹으로 묶어 정리
    - dependencies: 런타임에 필요로 하는 패키지의 종속성을 정의
    - devDependencies: 개발 환경에서 필요로 하는 패키지의 종속성을 정의
    - peerDependencies: 패키지가 호스트 애플리케이션과 함께 사용될 때 필요한 종속성을 정의
        - 예를 들어 패키지 A가 B의 특정 버전과 함께 사용되어야 하는 경우, 패키지 A의 peerDependencies에 패키지 B와 해당 버전을 명시할 수 있습니다.
    
    ```tsx
    "dependencies": {
        "@types/node": "20.1.4",
        "axios": "^1.4.0",
        "eslint-config-custom": "workspace:^"
      },
      "devDependencies": {
        "tsconfig": "workspace:^"
      },
      "peerDependencies": {
        "@tanstack/react-query": "^4.29.7"
      }
    ```

### npm과 yarn의 차이점 ⭐️

npm과 yarn은 기본적으로 비슷한 목적을 가지고 있지만, 몇가지 차이점을 가지고 있습니다.

1. 설치 프로세스를 처리하는 방법
    
    npm은 패키지를 한 번에 하나씩 순차적으로 설치합니다.
    
    yarn은 여러 패키지를 동시에 가져오고 설치하도록 최적화되어 있어 패키지 설치 속도 측면에서 npm보다 빠릅니다.
    
2. 보안 측면
    
    yarn은 보안 측면에서 npm보다 더 안전한 것으로 알려져 있습니다. npm은 자동으로 패키지에 포함된 다른 패키지 코드를 실행합니다. 이로 인해 보안 시스템에 몇 가지 취약성이 발생하며 나중에 심각한 문제가 발생할 수 있습니다. 반면에 yarn은 yarn.lock 또는 package.json파일에 있는 파일만을 설치합니다. 보안은 yarn의 핵심 기능 중 하나이지만 최근 npm의 업데이트에서 npm의 보안 업데이트도 크게 향상되었습니다.
    

두 도구는 대부분의 JavaScript 프로젝트에서 호환되며, 패키지 설치와 관리 작업에서 유사한 명령 및 기능을 제공합니다. 프로젝트에 따라 개발자가 선호하는 패키지 매니저를 선택하여 사용할 수 있습니다.

### but . . .😭

모든 측면에서 npm보다 yarn이 뛰어난 것 같지만 현재 2022년 9월 기준으로 yarn classic 업데이트가 멈췄습니다. 주요 이유로는 아마 yarn2(yarn berry)개발에 집중하고 있기 때문입니다. 따라서 새로운 프로젝트를 시작하거나 기존 프로젝트를 업그레이드 할 때에는 yarn classic은 지양하는 것이 좋을 것 같습니다. 그러나 기존에  yarn classic을 사용하고 있는 프로젝트라면 계속해서 yarn classic을 사용해도 문제 없이 유지할 수 있습니다.