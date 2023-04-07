## 4/7
<details>
<summary style="Font-Weight:300">발표내용</summary>
<div markdown="1">
  
<br/>  
스터디 날짜: 4월 7일 (금)

[@Seo0H](https://github.com/Seo0H): [리액트의 랜더링 과정](https://www.notion.so/Study-e79766bae495432f96d48d1ba80849a6?p=2677a67fb6554009b8365ade095951df&pm=s)  
[@Sion](https://github.com/yoosion030): [리액트를 쓰는 이유](https://www.notion.so/React-ec776ff2d97f4c0597fed1a875adaad7)  
[@Ryong](https://github.com/Ryong-E): [ref로 DOM 변경 시 주의할 점](https://www.notion.so/ref-DOM-016c95002c494c64865446afeca9e412)  
[@Saemi](https://github.com/shinpanda) : [Virtual DOM](https://www.notion.so/Virtual-DOM-Virtual-DOM-2075009d4cbd4e5cb1f9825daddf45cc)  

### 토의 내용

**발표 이후, 궁금한 점들**

![Virtual DOM과 렌더링](https://file.notion.so/f/s/4bd31dc7-8418-454e-b1df-7a2d6b5b78f9/Untitled.png?id=e91c98bb-dbbc-42c9-80ae-0a3d961adcaf&table=block&spaceId=6ba9b2db-2e21-46dd-abb4-8dec692bc063&expirationTimestamp=1680957128401&signature=uTn9i_Cc5MhmvDlGRmLJSzWYLPR9CoDx3m6RFNjqmgo&downloadName=Untitled.png)

Virtual DOM과 렌더링

- Virtual DOM을 사용하는 이유가 repainting,reflow를 줄이기 위해서 사용하는데, 
리액트 랜더링 후 마지막에 브라우저 랜더링을 하니까 필요없는것이 아닌가?
- 리액트 렌더링과 브라우저 렌더링 ( 리액트 공식 문서에선 페인트 )는 어떻게 연결되어 있는건지?

### 결론

리액트 렌더링 (트리거, 렌더링, 커밋) 이후 브라우저 렌더링이 일어난다.

만약 변경 사항이 있다면, 실제 DOM에서 변경된 노드만 탈락시키고 그 부분만 ‘브라우저 렌더링’ 과정을 거친다.

render될 때 브라우저 렌더링 과정을 하여 바뀐 부분만 변경해주는 것을 의미함.

그러므로 render가 되면 Virtual DOM 부분과 DOM 부분의 차이점을 비교하여(리액트 렌더링) 바뀐 부분만 변경해주는 것이지 브라우저 전체가 렌더링 되는 것이 아님!

Virtual DOM을 사용함으로써 DOM의 update부분을 일괄로 처리해서 실제 DOM의 리렌더링(repainting,reflow)을 최소화 할 수 있다

### 추가 자료

[https://d2.naver.com/helloworld/59361](https://d2.naver.com/helloworld/59361)

웹킷은 요소를 배치하는데 "배치(layout)" 라는 용어를 사용하지만, 게코는 "리플로우(reflow)" 라고 부른다.

![Untitled](https://file.notion.so/f/s/03e8a24f-ddbe-42a1-b210-5abcbc42ce36/Untitled.png?id=2083bcea-931c-4a13-ac0f-2983aaa80db7&table=block&spaceId=6ba9b2db-2e21-46dd-abb4-8dec692bc063&expirationTimestamp=1680957143737&signature=UoT10DUhx3h2zAw9UsOtjiSe9UCt_Wnqd3Esi46DTNI&downloadName=Untitled.png)
</pre>
</div>
</details>