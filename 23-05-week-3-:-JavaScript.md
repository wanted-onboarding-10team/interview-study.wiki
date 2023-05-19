## 발표 내용

> 스터디 날짜: 5월 19일 (금)
> 

[@seo0h](https://github.com/yoosion030) : [Promise](https://seo0h.notion.site/Promise-e77fc915ccb9419ba97deaba3e97a95f) <br/>
[@Suwan](https://github.com/skdoqj) : [null, undefined, undeclared의 차이점 +NaN](https://www.notion.so/null-undefined-undeclared-NaN-33717d8c73d34e70870afe00eaf46d82?pvs=4) <br/>
[@shinpanda](https://github.com/shinpanda) : [디바운스와 쓰로틀링이란?](https://www.notion.so/shinpanda/96f5f53b75d54a31b3cef62affc0a5b7?pvs=4)

---

### Promise

#### 자바스크립트에서의 Promise

자바스크립트에서의 Promise 비동기 작업을 처리하기 위한 객체입니다.

비동기 작업의 결과로 대기(panding), 이행(fulfilled), 거부(rejected) 상태를 가집니다.

비동기 작업을 간결하고 가독성 있게 처리할 수 있으며, 비동기 작업의 성공 또는 실패와 관련된 로직을 명확히 나타낼 수 있습니다. 여러개의 비동기 작업을 조합하거나 순차적으로 실행할 수 있는 유용한 메서드를 제공합니다.

> 🔔 Promise 는 컴퓨터 과학의 Future / Promise 추상화를 기반으로 구현 된 것입니다. <br />
> 넓은 의미에서 Future / Promise는 미래 또는 약속을 사용할 수 있는 값으로 생각하는 것입니다. <br />

> JS의 Promises 사양 (Promises/A+, 2013)은 단일 인터페이스만 정의하고, promise를 완료하거나 수행하는 세부 사항은 사양을 구현하는 사람에게 맡기고 있다는 것 정도 알고 있으면 좋을 것 같습니다.

#### Promise의 등장 이유 : 콜백 지옥
콜백이란, 나중에 호출할 함수를 의미합니다. 역시 비동기 작업을 처리하기 위해 사용되는 함수로써 일반적으로 다른 함수에 인자로 전달되어 특정 조건이 충족되거나, 비동기 작업이 완료된 이후 호출되는 함수를 의미합니다.
```

loadScript('1.js', function(error, script) {

  if (error) {
    handleError(error);
  } else {
    // ...
    loadScript('2.js', function(error, script) {
      if (error) {
        handleError(error);
      } else {
        // ...
        loadScript('3.js', function(error, script) {
          if (error) {
            handleError(error);
          } else {
            // 모든 스크립트가 로딩된 후, 실행 흐름이 이어집니다. (*)
          }
        });

      }
    })
  }
});
```

이는 위와 같은 ‘콜백 지옥(callback hell)’ 혹은 '멸망의 피라미드(pyramid of doom)'가 만들어지게 됩니다. 이런 코드는 깊은 중첩을 가지고 있어 가독성이 매우 좋지 않습니다.

Promise는 이런 문제 해결을 위한 대리자로써 비동기 메서드를 마치 동기 메서드처럼 다룰 수 있게 해줍니다. 다만 최종 결과를 반환하는 것이 아닌 미래의 ‘약속’ 을 반환합니다.

#### Promise의 상태

`Promise`는 다음 중 하나의 상태를 가집니다.

- **대기(*pending)***: 이행하지도, 거부하지도 않은 초기 상태.
- **이행(*fulfilled)***: 연산이 성공적으로 완료됨.
- **거부(*rejected)***: 연산이 실패함.

이행이나 거부될 때, 프로미스의 `then` 메서드에 의해 대기열(큐)에 추가된 처리기들이 호출됩니다.

---
### null, undefined, undeclared의 차이점 +NaN

#### undefined
변수를 선언하고 값을 할당하지 않은 상태
#### null 
변수를 선언하고 빈 값을 할당한 상테(빈 객체)
의도적으로 비어있음을 표현한다
#### undeclared
변수 자체가 선언조차 되어있지 않은 상태

typeof 결과로는 "undefined"를 뱉는다.
브라우저가 오류 처리를 하지 않도록 한다.

#### NaN
"Not-a-Number"의 약어이다.
표현 불가능한 수치형 결과를 나타내는 값이며,
이 속성은 값이 유효한 숫자가 아니라는 것을 나타낸다.

* isNaN() 함수란?
isNaN() 함수는 인자로 받은 값이 숫자가 아니거나 NaN이면 true를 리턴한다.

#### 추가정보
* typeof undefined는 출력하면 undefined이다.
* typeof null은 출력하면 object이다. 하지만 이는 여전히 원시 타입(primitive value)로, JavaScript에서는 구현 버그로 간주한다.
* undefined == null은 true이다.

---

디바운스와 쓰로틀링은 짧은 시간 내에 같은 함수가 호출되는 현상을 방지하는 기법이다.
디바운스 : 여러 번 같은 함수를 호출할 때 가장 마지막의 함수를 실행
쓰로틀링 : 마지막 이벤트가 발생한 후부터 특정 시간동안 함수를 호출하지 않게 한다.