https://medium.com/dev-channel/custom-elements-that-work-anywhere-898e1dd2bc48#.48oqv1c7c

### 어디에서나 동작하는 커스텀 엘리먼트(Custom Elements)

Safari Tech Preview 17에서는 이제 "어디에서나 사용할 수 있는" 커스텀 엘리먼트에 대해 발표했다. 이는 안정화 버전이 머지않아 출시 된다는 것을 의미한다. 이후 더 많은 브라우저들이 커스텀 엘리먼트를 채택하기 시작하고 있기 때문에 지난 몇 년간 그에 대한 구축과 강연을 통해 배운 것에 대한 패턴 중 일부를 공유하기에 좋은 시기라고 생각했다.

[커스텀 엘리먼트의 유형](https://medium.com/dev-channel/the-case-for-custom-elements-part-1-65d807b4b439#.k01lrnv97)이란 글에서 커스텀 엘리먼트는 HTML이 동작하는 모든 상황에서 동작할 수 있어야 한다고 지적 했었다. 여기에는 인기있는 프레임워크에서 사용되는 것도 포함한다. 이를 위해 이 글에서 공유하는 패턴은 고품질 구성 요소를 작성하는데 도움을 줄 뿐만 아니라 프레임워크 상호 운용성에도 도움이 된다. 특히 나에게 가장 익숙한 React와 Angular2를 언급 할 것이지만, 이상적으로 이러한 패턴은 모든 프레임워크/라이브러리와의 상호 운용성에 도움이 된다.

### 속성을 사실의 근거로 사용해야 한다
모든 HTML 엘리먼트는 애트리뷰트(attributes)와 프로퍼티(properties)를 통해 상태를 전달받을 수 있다. 전통적인 애트리뷰트는 엘리먼트의 초기 상태를 설정하는데 사용되지만 시간이 지남에 따라 엘리먼트가 변경되도 업데이트하지 않는다. 예를 들면

```html
<input type=”checkbox” checked>
```

위의 코드는 체크된 체크박스를 렌더링 할 것이다. 체크박스를 클릭하면 체크박스의 체크는 지워지지만 `checked` 애트리뷰트는 여전히 DOM에 존재할 것이다.

![](https://cdn-images-1.medium.com/max/800/0*_KQLuPH0n6lYbood.gif)




