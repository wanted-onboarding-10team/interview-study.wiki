## 발표 내용

> 스터디 날짜: 7월 7일 (금)

[@suwan](https://github.com/seo0h) : [REST / RESTful API](https://seo0h.notion.site/REST-RESTful-API-91eac829dea74a32ba157adc7ba6a9d1?pvs=4) <br/>
[@sion](https://github.com/yoosion030)  : [animation & keyframes](https://www.notion.so/yoosion030/animation-keyframes-b7367d2d30bc4e5ba213f00a2dcad760?pvs=4)

---

CSS에서 애니메이션을 구현하려면 animation 속성와 keyframes에 대해 알아야 합니다 

여러 애니메이션을 구현하기위해 animation과 Keyframes 속성에 대해 알아보겠습니다!

## 1. @Keyframes

keyframes는 CSS 애니메이션 구간을 정하고 각 구간별로 어떤 스타일을 적용시킬지 정하는 문법입니다.

keyframes를 사용하기 위해선 3가지가 필요합니다.

- animation name: 사용자 지정 애니메이션 이름
- stage: from ~ to, 0 ~ 100%의 구간(스테이지)
- style: 각 스테이지에 적용시킬 스타일

```css
@keyframes [animation name]{
  stage {
		style
	}
}
```

예제를 살펴보겠습니다.

```css
@keyframes fadeOut {
	0% {
		opacity: 1;
	}
	100% {
		opacity: 1;
	}
}
```

애니메이션 이름이 fadeOut이고, 0 ~ 100% 구간에 opacity 속성을 변경하는 애니메이션입니다.
아래와 같이 from ~ to를 사용할수도 있습니다.

```css
@keyframes fadeOut {
	from {
		opacity: 1;
	}
	to {
		opacity: 1;
	}
}
```

## 2. Animation

animation 속성은 keyframes 애니메이션의 지속시간, 속도 조절 등을 지정할 수 있습니다.

- animation-name: @keyframes 이름
- animation-duration: 키프레임이 동작하는 시간
- animation-timing-function: 애니메이션 속도 조절 / 그래프 ( linear / ease / ease-in / ease-out / ease-in-out / cubic-bezier )
- animation-delay: 애니메이션 시작하기 전 지연시간 설정, 3초로 설정하면 3초후에 애니메이션 실행
- animation-iteration-count: 반복 횟수( number / infinite )
- animation-direction: 반복 방향 설정 ( 정방향 / 역방향 / 번갈아가며)
- animation-fill-mode: 애니메이션 시작 / 끝 상태 제어 ( none / forwords / backwords / both )

**8개의 속성은 animation 속성 1개로 표현할 수 있습니다.**

```css
animation-name: rotate;
animation-duration: 2s;
animation-iteration-count: infinite;
animation-timing-function: ease;
```

```css
animation: rotate 2s infinite ease;
```