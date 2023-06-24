## 발표 내용

> 스터디 날짜: 6월 16일 (금)


[@seo0h](https://github.com/seo0h) : [FLUX 아키택쳐](https://www.notion.so/seo0h/FLUX-f49fb77c9f794676a43ebdfdbe7055e2?pvs=4) <br/>
[@Ryong-E](https://github.com/Ryong-E) : [memo / useMemo](https://www.notion.so/memo-useMemo-279aa7f6da66442c927ddd931bf77da0?pvs=4)<br/>
[@shinpanda](https://github.com/shinpanda) : [React Query를 사용하실 경우, 어떤 설정을 해야 캐싱을 할 수 있나요?](https://www.notion.so/shinpanda/React-Query-9d608643456b4184a819657f0cff5c01?pvs=4) <br/>
[@sion](https://www.notion.so/yoosion030/3e736fb1816c48d59fd65c7ede3a6445?pvs=4) <br/>
[@Suwan](https://github.com/skdoqj) : [React의 Life Cycle API](https://www.notion.so/React-Life-Cycle-API-663d6e80ca78430db014dd29013ff6b1?pvs=4)

---

## FLUX 아키택쳐
프로젝트에 상태 관리를 따로 해주었다면, 꼬리질문으로 받을 수 있는 주제입니다.
Redux나 MobX, Recoil 과 같은 상태관리 라이브러리의 기조가 된 아키택쳐입니다.

1. **FLUX 아키택쳐란 무엇인가요?**
    
    FLUX 아키텍처는 **React 애플리케이션에서 사용되는 상태 관리 패턴**입니다. 이 아키텍처는 **단방향 데이터 흐름**을 기반으로 하며, 애플리케이션의 상태를 예측 가능하고 일관성 있게 관리할 수 있도록 도와줍니다.
    
2. **FLUX 아키택쳐의 구성요소를 말해주세요.**
    
    **액션, 디스패쳐, 스토어, 뷰** 로 구성되어 있습니다.
    
    **액션은 애플리케이션에서 발생하는 이벤트나 상호작용**을 나타냅니다.
    
    **디스패처는 액션을 받아서 스토어에게 전달하는 역할**입니다.
    
    **스토어는 액션을 받아서 상태를 업데이트하고, 변경된 상태를 뷰에게 전달**합니다.
    
    **뷰는 사용자 인터페이스**를 나타냅니다. 유저 이벤트를 받아 액션을 발생시키며 스토어에게 상태 변경을 요청합니다.
#### 출처

https://github.com/facebookarchive/flux/tree/main/examples/flux-concepts <br />
https://facebookarchive.github.io/flux/docs/in-depth-overview

---

- React Query를 사용하실 경우, 어떤 설정을 해야 캐싱을 할 수 있나요?  
    
React Query를 사용할 경우, 캐싱을 사용하려면 staleTime과 cacheTime을 설정해야 합니다.
가져온 데이터의 상태가 stale 상태이면 서버에 데이터를 다시 요청하게 되는데, 이 데이터가 특정 시간이 지나면 fresh한 상태에서 stale 상태로 변경하도록 staleTime이 기본값으로 0초로 설정되어 있어, 무조건 서버에 새로운 데이터를 요청합니다. 따라서 캐싱할 시간을 staleTime과 cacheTime에 적절하게 설정해야 합니다.


--- 
### 패키지 매니저가 하는 일

1. 패키지의 dependency 관리
2. 패키지의 보안 관리
3. 패키지 압축 해제
4. 여러 패키지를 기능에 따라 그룹으로 묶어 정리
    - dependencies: 런타임에 필요로 하는 패키지의 종속성을 정의
    - devDependencies: 개발 환경에서 필요로 하는 패키지의 종속성을 정의
    - peerDependencies: 패키지가 호스트 애플리케이션과 함께 사용될 때 필요한 종속성을 정의
        - 예를 들어 패키지 A가 B의 특정 버전과 함께 사용되어야 하는 경우, 패키지 A의 peerDependencies에 패키지 B와 해당 버전을 명시할 수 있습니다.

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


--- 
## React의 Life Cycle API

라이프 사이클은 컴포넌트가 실행되거나, 업데이트 또는 제거될 때 특정한 이벤트들을 호출하는 것입니다.
이러한 리액트의 라이프 사이클은 클래스 컴포넌트에서만 사용할 수 있으며,함수 컴포넌트에서 사용하고 싶을 경우에는 리액트 훅인 `useEffect`를 이용하여 비슷하게 작업을 할 수가 있습니다.

### 마운트 단계
- constructor :컴포넌트 생성자 메서드
- getDerivedStateFromProps :props로 받아온 것을 state에 동기화
- render
- componentDidMount :컴포넌트가 브라우저에 나타난 시점의 행동

### 업데이트 단계
- getDerivedStateFromProps
- shouldComponentUpdate :컴포넌트 리렌더링 결정
- render
- getSnapshotBeforeUpdate :DOM 상태가 변경이 되기전의 값을 반환
- componentDidUpdate :갱신이 일어난 직후에 호출된다. 이전의 props와 현재의 props를 비교할 수 있다

### 언마운트 단계
- componentWillUnmount :컴포넌트가 사라지기 직전에 호출
