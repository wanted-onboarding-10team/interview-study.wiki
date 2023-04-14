## 발표 내용

> 스터디 날짜: 4월 14일 (금)
> 

[[@Seo0H](https://github.com/Seo0H)](https://github.com/Seo0H) : **[[Event Loop](https://www.notion.so/Event-Loop-4cb0664c2f024887b868b362684718ca)](https://www.notion.so/Event-Loop-4cb0664c2f024887b868b362684718ca)**

[[@Ryong](https://github.com/Ryong-E)](https://github.com/Ryong-E) : [[프로토타입, 상속개념을 자바스크립트에서 어떻게 구현하는지](https://www.notion.so/0381e6325f984e67a2b7caf384447c9b)](https://www.notion.so/0381e6325f984e67a2b7caf384447c9b)

## Event Loop

JavaScript의 Event Loop는 싱글 스레드로 작동하는 자바스크립트의 **비동기적 작업을 처리하기 위한 기술**입니다. 이는 **호출 스택과 큐를 모니터링하며 스택이 비게 되면 큐에서 태스크를 가져와 스택에 넣습니다.** 

### Event Loop의 구성요소

**Call Stack** (호출 스택)

**Memory Heap** (메모리 힙 또는 힙)

**Web API(브라우저 환경)** 

**Queue**

처리할 메시지의 대기열.  각각의 메시지는 메시지를 처리하기 위한 함수가 연결되어 있습니다.

- **Render Queue**
- **[[Task Queue](https://html.spec.whatwg.org/multipage/webappapis.html#task-queue)](https://html.spec.whatwg.org/multipage/webappapis.html#task-queue):**
- **[[Microtask Queue](https://html.spec.whatwg.org/multipage/webappapis.html#microtask-queue)](https://html.spec.whatwg.org/multipage/webappapis.html#microtask-queue)**

**[[Event Loop](https://ko.javascript.info/event-loop)](https://ko.javascript.info/event-loop)** 

## Prototype

- 상속
    - 프로토타입 체인이란
- 프로토타입이란
- 왜 \_\_proto\_\_으로 프로토타입에 접근하는지
- \_\_proto\_\_와 prototype의 차이점
- instanceOf 연산자란

## 출처

[https://www.youtube.com/watch?v=8aGhZQkoFbQ&t=250s](https://www.youtube.com/watch?v=8aGhZQkoFbQ&t=250s)

[https://www.youtube.com/watch?v=cCOL7MC4Pl0&t=773s](https://www.youtube.com/watch?v=cCOL7MC4Pl0&t=773s)

[https://lightmap.dev/how-does-javascript-even-work-1#heading-javascript-and-the-single-thread](https://lightmap.dev/how-does-javascript-even-work-1#heading-javascript-and-the-single-thread)

[[https://medium.com/sjk5766/javascript-비동기-핵심-event-loop-정리-422eb29231a8](https://medium.com/sjk5766/javascript-%EB%B9%84%EB%8F%99%EA%B8%B0-%ED%95%B5%EC%8B%AC-event-loop-%EC%A0%95%EB%A6%AC-422eb29231a8)](https://medium.com/sjk5766/javascript-%EB%B9%84%EB%8F%99%EA%B8%B0-%ED%95%B5%EC%8B%AC-event-loop-%EC%A0%95%EB%A6%AC-422eb29231a8)

[https://html.spec.whatwg.org/multipage/webappapis.html#event-loops](https://html.spec.whatwg.org/multipage/webappapis.html#event-loops)
[https://ko.javascript.info/event-loop#ref-409](https://ko.javascript.info/event-loop#ref-409)
[https://chanmi-lee.github.io/articles/2020-06/JavaScript-Visualized-Event-Loop](https://chanmi-lee.github.io/articles/2020-06/JavaScript-Visualized-Event-Loop)

deep dive 모던 자바스크립트