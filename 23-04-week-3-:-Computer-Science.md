## 발표 내용

> 스터디 날짜: 4월 21일 (금)
> 

[@Seo0H](https://github.com/Seo0H) : [시간복잡도,공간복잡도](https://www.notion.so/facb3047a3464d18b1c0a668f96eb5eb) <br/>
[@Ryong](https://github.com/Ryong-E): [TCP/IP](https://www.notion.so/2e17f614273a4b90b0df5c1d11ac6bb6) <br/>
[@Sion](https://github.com/yoosion030): [CORS](https://www.notion.so/Cross-Origin-Resource-Sharing-CORS-748761dc14d041f781122d12b46bf2b2) <br/>
[@Saemi](https://github.com/shinpanda) : [Virtual DOM](https://www.notion.so/2075009d4cbd4e5cb1f9825daddf45cc) <br/>


### 시간복잡도, 공간복잡도

- 점근적 표기법이란?
    
     중요하지 않은 항목을 제거하여 함수식 표현하는 것을 **점근적 표기법** 이라 합니다.
    
    점근적 표기의 3가지 형태:  big-Θ(Theta), big-O, big-Ω(Omega)

### 시간 복잡도

#### Big O 표기: 최악의 경우를 가정한 표기법</p>


Big-O 표기법 | 설명 | 예시
-- | -- | --
O(1) | 상수 시간 | 스택에서 Push, Pop 등
O(log n) | 로그 시간 |  
기본적인 2는 상수이기에 제외하고 표기 | 이진 검색 등 |  
O(n) | 선형 시간 | for 문 등
O(n log n) | 로그 선형 시간 | 퀵 정렬(quick sort), 병합정렬(merge sort), 힙 정렬(heap Sort) 등
O(n^2) | 제곱 시간 (2차 시간) | 이중 for 문, 삽입정렬(insertion sort), 거품정렬(bubble sort), 선택정렬(selection sort) 등
O(2^n) | 지수 시간 | 피보나치 수열 등



#### 공간 복잡도 : 알고리즘의 메모리 사용량이 입력 크기에 대해 어떻게 증가하는지를 분석하는 것

### TCP/IP

- TCP/IP의 4계층 구조
- 각 계층의 역할 설명
    - 애플리케이션 계층
    - 전송 계층
    - 인터넷계층
    - 링크계층
- TCP의 3way-handshaking, 4way-handshaking

### CORS

- 정의
    
    CORS는 `Cross-Origin Resource Sharing`의 약자로 교차 출처 리소스 공유 정책입니다. 
    **한 origin에서 다른 origin에 접근할 수 있는 권한**을 부여하도록 브라우저에 알려주는 체제입니다.
    
- Origin(출처)
    - URL의 Protocol과 Host, Port를 합친 것입니다.
    - `window.location.origin 이렇게` origin 값을 접근할 수 있습니다.
- 동일 출처 정책 (Same-Origin Policy)
    - 동일한 Origin에서만 공유할 수 있다는 규칙
    - 외부의 악의적인 리소스를 막기위해 보안적인 이유로 브라우저에서 사전에 방지
- 요청 방식에 따라 CORS에러 발생 여부
    - (1) <img>, <video>, <script>, <link> 태그 등
        - 기본적으로 Cross-Origin 정책을 지원함 → 외부 리소스 접근 가능
    - (2) XMLHttpRequest, Fetch API 스크립트
        - 기본적으로 Same-Origin 정책을 따름 → 외부 리소스 접근 불가능
- CORS 해결
    - (1) 백엔드 ⇒ Access-Control-Allow-Origin
        - 서버에서 Access-Control-Allow-Origin 헤더에 허용할 origin을 기재
    - (2) 프론트 ⇒ Proxy
        - 프록시 서버는 클라이언트가 프록시 서버 자신을 통해서 다른 네트워크 서비스에 간접적으로 접속


### **동기와 비동기, 블로킹과 논블로킹의 차이**

- 동기/비동기는 작업 중 호출하는 함수의 “작업 완료 여부”를 신경쓰는지에 대한 관점으로 볼 수 있고, 블로킹/논블로킹은 “제어권이 누구에게 있느냐”의 관점으로으로 볼 수 있습니다.
- 동기는 대상의 작업이 완료되었는지를 계속 확인하는 반면, 비동기는 대상의 작업 완료 여부를 신경쓰지 않습니다.
- 블로킹 방식은 대상의 작업이 끝날 때까지 제어권을 대상이 가지고 있는 것을 의미합니다. 따라서, 대상의 작업이 끝날 때까지 다른 일을 하지 못 하고 기다립니다. 그리고 논블로킹은 대상의 작업 완료여부와 상관없이 자신의 작업을 그대로 수행합니다.












































































