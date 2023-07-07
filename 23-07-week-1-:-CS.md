## 발표 내용

> 스터디 날짜: 7월 7일 (금)

[@seo0h](https://github.com/seo0h) : [REST / RESTful API](https://seo0h.notion.site/REST-RESTful-API-91eac829dea74a32ba157adc7ba6a9d1?pvs=4) <br/>
[@sion](https://github.com/yoosion030) 

---

## REST란?

- REST는 **HTTP를 기반**으로 한 웹 서비스 아키텍처 스타일 입니다.
- **Representational State Transfer라는 용어의 약자**입니다. 한국어로 번역해보자면 **“상태 전달”** 또는 **“표현 상태 전송”** 정도로 번역할 수 있습니다.
- 두 컴퓨터 시스템이 인터넷을 통해 정보를 안전하게 교환하기 위해 사용하는 인터페이스 입니다.

## 구성 요소

- **자원(Resorce)** - HTTP URI
- **행위(Verb)** - HTTP METHOD
- **표현(Representations)** : HTTP Pay Load

## REST의 특징

1. **Uniform Interface (일관된 인터페이스)**
    
    Uniform Interface는 URI로 지정한 리소스에 대한 조작을 통일되고 한정적인 인터페이스로 수행하는 아키텍처 스타일
    
2. **Stateless (무상태성)**
    
    상태 정보를 저장하지 않음으로써 서비스의 자유도가 높아지고, 서버에서 불필요한 정보를 관리하지 않음으로써 구현이 단순해짐.
    
3. **Cacheable (캐시 가능한)**
    
    HTTP기존 웹표준을 사용하기에 기존 웹에서 사용하던 인프라를 그대로 사용 가능. 
    
4. **Self-descriptiveness (자체 표현 구조)**
    
    REST 메세지만 보고 이를 쉽게 이해 가능한 자체 표현 구조를 지님
    
5. **Server-Client 구조**
    
    REST 서버는 API 제공, 클라이언트는 사용자 인증, 컨텍스트 등을 직접 관리하는 구조로 이루어짐. 각자의 일에만 관심을 가지면 되기에 개발 내용이 명확해지고 의존성이 줄어듦
    
6. **계층형 구조**
    
    REST서버는 다중 계층으로 구성될 수 있으며 여러 계층(보안, 암호화 등) 을 추가 가능한 유연성을 가지고 있음.

## RESTful API란?

- REST 원칙을 적용해 **서비스 API를 설계** 한 것을 의미합니다.

## 출처

- [NHN Cloud Mettup REST API 제대로 알고 사용하기](https://meetup.nhncloud.com/posts/92)
- [Esoolgnah/Frontend-Interview-Questions/rest-api](https://github.com/Esoolgnah/Frontend-Interview-Questions/blob/main/Notes/important-5/rest-api.md)
