## 발표 내용

> 스터디 날짜: 6월 2일 (금)
> 

[@seo0h](https://github.com/seo0h) : [HTTP/HTTPS](https://seo0h.notion.site/HTTP-HTTPS-65b539619b0244abb378e8fdf394d645) <br/>
[@Suwan](https://github.com/skdoqj) : [null, undefined, undeclared의 차이점 +NaN](https://www.notion.so/null-undefined-undeclared-NaN-33717d8c73d34e70870afe00eaf46d82?pvs=4) <br/>
[@sion](https://github.com/yoosion030) : [List, Map, Set](https://www.notion.so/List-Map-Set-05c62e050f0141eaa736d6532a7e1ed7?pvs=4)<br/>
[@shinpanda](https://github.com/shinpanda) : [브라우저 스토리지](https://www.notion.so/shinpanda/39586801769c485d9ad2e1df72decda7?pvs=4) 

---

## HTTP / HTTPS

### HTTP 프로토콜이란?
HTTP는 데이터를 주고받기 위한 프로토콜이며, 서버-클라이언트 모델을 따릅니다. 비연결성, 무상태성 이라는 특징을 가져 쿠키와 세션과 같은 상태 정보 유지 기술이 등장하게 되었습니다.

### HTTP와 HTTPS의 차이점은?
이 둘의 차이점은 보안입니다. HTTP는 데이터를 평문으로 전달하는 반면 HTTPS 는 데이터를 암호화하여 전송합니다. SSL또는 TLS 프로토콜을 사용하여 데이터를 암호화합니다.

### 쿠키(Cookie)와 세션(Session)의 차이점에 대해 말해주세요.
둘 다 웹 애플리케이션에서 사용자 상태를 유지하고 관리하는 데 사용되는 메커니즘입니다.
쿠키는 클라이언트에 저장되고 클라이언트의 요청과 응답에 포함되며, 작은 양의 데이터를 저장하는 데 사용됩니다. 세션은 서버에 저장되고 세션 식별자를 클라이언트에 전달하여 사용자 상태를 관리하고 중요한 데이터를 안전하게 저장하는 데 사용됩니다.

### GET 과 POST 메소드의 차이점에 대해 알려주세요.
GET과 POST는 둘 다 **`<form>`** 태그의 **`method`** 속성으로 사용할 수 있지만, 가장 큰 차이점은 데이터의 전송 방식입니다.
GET은 데이터를 URL의 일부로 전송하며, POST는 HTTP 요청의 본문(body)에 데이터를 담아 전송합니다. 이로 인해 GET은 URL에 데이터가 노출되어 브라우저 기록에 남을 수 있으며, 북마크로 저장할 수도 있습니다. 이러한 특징으로 인해 GET은 POST보다 상대적으로 보안에 취약할 수 있습니다.

---
## List, Map, Set
큰 특징으로 정리하자면 List는 순서가 존재하여 인덱스로 접근을 할 수 있고, 중복을 허용합니다.

Map은 Key와 Value로 이루어진 데이터의 집합입니다. Key는 중복될 수 없습니다.

Set은 중복되지 않은 데이터의 집합입니다.

자료구조 | 중복 | 순서(인덱스 존재?) | 특징
-- | -- | -- | --
List | O | O | 가변적, 인덱스로 요소 접근 가능.
Map | Key 중복 X, Value 중복 O | X | Key와 Value로 이루어진 집합.
Set | X | X | 중복된 데이터를 허용하지 않음.

---
## 브라우저 스토리지
- 브라우저 스토로지에는 쿠키, 로컬 스토리지, 세션 스토리지, IndexedDB가 있습니다.
- 쿠키, 로컬 스토리지, 세션 스토리지는 모두 문자열로 저장하는 키-값 저장소로, 
로컬 스토리지나 세션 스토리지는 한 세션 내에서 서버로 보낼 필요 없는 정보 등을 저장할 때 사용하며,  
로컬스토리지는 만료 시간이 없는 반면 세션 스토리지는 탭이나 창을 종료할 때, 만료됩니다.  
쿠키는 모든 요청이 서버와 통신을 하며, 만료 시간이 있습니다. 만약 쿠키의 만료 시간이 지정되지 않았다면, 브라우저 세션이 끝날 때 만료됩니다. 
IndexedDB는 대용량 데이터를 처리하거나 복잡한 작업에 사용하는 클라이언트 측 저장소로 키-값 뿐 아니라 객체도 저장을 할 수 있습니다.
