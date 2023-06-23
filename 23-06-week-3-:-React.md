## 발표 내용

> 스터디 날짜: 6월 16일 (금)


[@seo0h](https://github.com/seo0h) : [FLUX 아키택쳐](https://www.notion.so/seo0h/FLUX-f49fb77c9f794676a43ebdfdbe7055e2?pvs=4) <br/>
[@Suwan](https://github.com/skdoqj) : [시맨틱 태그](https://www.notion.so/5a615bc6f1024638b5331bfd06241277?pvs=21) <br/>
[@Ryong-E](https://github.com/Ryong-E) : [memo / useMemo](https://www.notion.so/memo-useMemo-279aa7f6da66442c927ddd931bf77da0?pvs=4)<br/>
[@shinpanda](https://github.com/shinpanda) : [React Query를 사용하실 경우, 어떤 설정을 해야 캐싱을 할 수 있나요?](https://www.notion.so/shinpanda/React-Query-9d608643456b4184a819657f0cff5c01?pvs=4)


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
