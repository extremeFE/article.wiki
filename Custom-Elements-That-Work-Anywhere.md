https://medium.com/dev-channel/custom-elements-that-work-anywhere-898e1dd2bc48#.48oqv1c7c

### 어디에서나 동작하는 커스텀 엘리먼트(Custom Elements)

Safari Tech Preview 17에서는 "어디에서나 사용할 수 있는" 커스텀 엘리먼트(Custom Elements)에 대해 발표했다. 이는 안정화 버전이 머지않아 출시 된다는 것을 의미한다. 이후 더 많은 브라우저들이 커스텀 엘리먼트를 채택하기 시작하고 있기 때문에 지난 몇 년간 그에 대한 구축과 강연을 통해 배운 것에 대한 패턴 중 일부를 공유하기에 좋은 시기라고 생각했다.

[커스텀 엘리먼트의 유형](https://medium.com/dev-channel/the-case-for-custom-elements-part-1-65d807b4b439#.k01lrnv97)이란 글에서 커스텀 엘리먼트는 HTML이 동작하는 모든 상황에서 동작할 수 있어야 한다고 지적 했었다. 여기에는 인기있는 프레임워크에서 사용되는 것도 포함한다. 이를 위해 이 글에서 공유하는 패턴은 고품질 구성 요소를 작성하는데 도움을 줄 뿐만 아니라 프레임워크 상호 운용성에도 도움이 된다. 특히 나에게 가장 익숙한 React와 Angular2를 언급 할 것이지만, 이상적으로 이러한 패턴은 모든 프레임워크/라이브러리와의 상호 운용성에 도움이 된다.

### 프로퍼티(properties)를 사실의 근거로 사용해야 한다
모든 HTML 엘리먼트는 애트리뷰트(attributes)와 프로퍼티(properties)를 통해 상태를 전달받을 수 있다. 전통적인 애트리뷰트는 엘리먼트의 초기 상태를 설정하는데 사용되지만 시간이 지남에 따라 엘리먼트가 변경되도 업데이트하지 않는다. 예를 들면

```html
<input type=”checkbox” checked>
```

위의 코드는 체크된 체크박스를 렌더링 할 것이다. 체크박스를 클릭하면 체크박스의 체크는 지워지지만 `checked` 애트리뷰트는 여전히 DOM에 존재할 것이다.

![](https://cdn-images-1.medium.com/max/800/0*_KQLuPH0n6lYbood.gif)


텍스트 `input`에 `value` 애트리뷰트를 설정한 다음 새로운 구문을 입력하는 경우에도 마찬가지다. `getAttribute('value')`를 호출하면 원본(진부한) 애트리뷰트 `value`가 생성된다. 그러나 `.value` 프로퍼티로 요청하는 경우 올바른 결과가 생성된다. 즉, **애트리뷰트는 초기 구성에 유용하고 프로퍼티는 상태를 반영하는데 적합하다**. 이것은 몇가지 요점으로 이어진다.

* 엘리먼트의 상태틑 항상 프로퍼티에 의해 결정될 수 있어야 하며 프로퍼티가 설정된 순서와는 관련이 없다.
* 노출된 모든 애트리뷰트에는 해당하는 프로퍼티가 있어야 한다.
* 애트리뷰트 업데이트에는 해당 프로퍼티 변경을 반영해야 한다.
* 프로퍼티 업데이트는 스타일이나 접근 가능성에 도움이 되는 경우에만 애트리뷰트에 반영되어야 한다.(예: 역할 프로퍼티 설정이 ARIA 역할 애트리뷰트에 반영되는 API를 노출 한 경우) 프로퍼티가 해당 애트리뷰트를 설정하고 `attributeChangedCallback`을 사용하는 경우 무한 루프를 방지하기 위해 보호 장치를 추가해야 한다.

다음 예제 엘리먼트는 위의 패턴을 따르는 `selected` 애트리뷰트/프로퍼티로 이루어진 `CustomMenu`다.

```javascript
class CustomMenu extends HTMLElement {  
  static get observedAttributes() {
    return ['selected'];
  }
  // Called anytime the 'selected' attribute is changed
  attributeChangedCallback(attrName, oldVal, newVal) {
    this[attrName] = newVal;
  }
  // Takes a numeric index value
  set selected(idx) {
    if (this._selected === idx) return;
    this._selected = idx;
    /* Update the DOM as necessary */
  }
  get selected() {
    return this._selected;
  }
}
```

이 패턴은 프레임워크와의 상호 운용성에 대해 생각할 때 특히 중요하다. Angular2에서는 다음 코드를 고려해야한다.

```xml
<custom-checkbox [checked]="item.inShoppingCart"></custom-checkbox>
```

이 예제는 엘리먼트의 체크된 상태를 모델값(이 경우 `item` 객체의 `inShoppingCart` 속성)과 같게 설정하는 단방향 데이터 바인딩이다. 여기에서는 애트리뷰트로 동작하는 것 처럼 보이지만 실제로는 Angular2가 엘리먼트에 프로퍼티를 설정하고 있다. 위의 코드는 기능적으로 다음과 같다.

```javascript
customCheckbox.checked = item.inShoppingCart;
```
> 참고: "Angular2"는 [애트리뷰트에 바인딩](https://angular.io/docs/ts/latest/guide/template-syntax.html#!#other-bindings)하는 특수 구문을 제공하지만 프로퍼티 바인딩을 선호한다

프레임워크가 애트리뷰트 보다 프로퍼티에 설정하는 것을 선호하는 이유 중 하나는 애트리뷰트가 문자열 값만 전달할 수 있는 반면 많은 프레임워크는 배열이나 객체와 같이 더 복잡한 데이터를 전달해야 하기 때문이다. 애트리뷰트로 복잡한 데이터를 전달하려면 데이터를 JSON 문자열로 직렬화한 후 애트리뷰트에 값을 설정한 다음 다른쪽에서 JSON을 파싱하여 다시 객체로 변환해야 한다. 모든 것에 프로퍼티를 사용하면 이러한 추가 작업을 피할 수 있다. 이것은 또한 애트리뷰트에서 또 다른 애트리뷰트로 데이터를 선언적으로 직렬화/비직렬화 하는 표준 기반 방식의 필요성을 강조한다. 오늘날 라이브러리는 이러한 한계를 JSX나 데이터 바인딩을 통해 해결해야하지만 복잡한 데이터를 선언적으로 전달하는 방법에 합의하면 플랫폼에 큰 도움이 될 것이다.

### 이벤트를 통한 데이터 출력

이 만트라(mastra, 주문)를 기억하자: "애트리뷰트와 프로퍼티를 통한 데이터, 이벤트를 통한 데이터 출력"

![](https://cdn-images-1.medium.com/max/800/0*1vlrGvNh2RwhgRlh.png)

우리는 이미 엘리먼트로 데이터를 가져오는 방법을 다뤘다. 이제 바깥 세상에 우리 상태가 바뀌었다고 이야기 하는 방법에 대해 이야기 하겠다.

DOM은 [CustomEvent 생성자](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent/CustomEvent) 형태로 이벤트를 전달하기 위한 쉬운 메커니즘을 제공한다. 사용자 정의 체크박스를 작성하고 사용자가 이를 클릭하는 경우, 체크된 상태가 변경 되었음을 바깥 세상에 알리는 것이 적절하다.

```javascript
class CustomCheckbox extends HTMLElement {  
  connectedCallback() {
    this.addEventListener(‘click’, this.onClick);
  }
  onClick(e) {
    // This should trigger a setter which updates the DOM
    this.checked = !this.checked;
    this.dispatchEvent(new CustomEvent(‘checked-changed’, {
      detail: { checked: this.checked }, bubbles: false
    }));
  }
}
```

프레임워크에는 이미 DOM 이벤트를 수신하기 위한 기본 제공 메커니즘이 있으므로 이 패턴을 사용하는 경우 컴포넌트로 작업할 수 있어야 한다. 예를 들어, React에서 이 체크 변경에 응답하기 위해 다음 코드와 같이 할 수 있다.

```javascript
class SignUp extends React.Component {  
  componentDidMount() {
    this.refs['signup'].addEventListener(
        'check-changed', this.onCheckChanged.bind(this)
    );
  }
  onCheckChanged(e) {
    /* Notify the outside world via callback or Redux */
  }
  render() {
    return (
      <div>
        <span>Join Our Newsletter!</span>
        <custom-checkbox
            ref="signup"
            checked={this.props.user.hasJoined}>
        </custom-checkbox>
      </div>
    );
  }
}
```

> 참고: [GitHub에서](https://github.com/facebook/react/issues/7901) 웹 컴포넌트와 React 간의 이벤트 처리기 상호 운용성 향상에 대한 지속적인 토론이 있다. 이 문제가 해결 될 때 까지 [`webcomponents/react-integration`](https://github.com/webcomponents/react-integration)같은 라이브러리를 사용하여 상호 운용성 문제를 원활하게 처리할 수 있다.

Angular2에서는

```xml
<span>Join Our Newsletter</span>  
<custom-checkbox  
    [checked]="user.hasJoined"
    (check-changed)=”user.hasJoined=$event.detail.checked”>
</custom-checkbox>
```

핵심은 우리가 바깥 세상에 우리 국가가 바뀌었다고 말하고 있다는 것이다. 하향식, 단방향 데이터 흐름 시스템의 경우 이는 모델과 일치하지 않는 변경사항을 되돌릴 수 있는 기회를 제공 하므로 중요하다. 예를 들어, React는 기본 `<input type="checkbox">` 엘리먼트에서 변경 이벤트를 수신하고, React의 내부 모델과 일치하지 않으면 변경 사항을 되돌린다. 커스텀 엘리먼트가 이 시스템에 맞는지 확인하는 것은 궁극적으로 전체 생태계에서 더 많은 사람들이 공유할 수 있음을 의미한다.

최근에 이 패턴을 보여주었을 때 누군가 프로퍼티 설정자 내부에서 이벤트를 전달하는 것이 더 좋은지에 대해 물었다. 예를 들어

```javascript
set checked(val) {  
  this._checked = val;
  /* do any other updates we need */
  this.dispatchEvent(new CustomEvent(‘check-changed’, {
      detail: checked: val
  }));
}
```

이렇게 하는 경우 이벤트에 대한 외부 리스너가 있으면 프로퍼티를 업데이트 하는 무한 루프가 발생할 수 있다. 네이티브 엘리먼트를 다시 살펴보면, 
일부 이벤트가 엘리먼트에 작용할 때만 이벤트가 전달되는 것 처럼 보인다(예: 클릭한 것, 입력한 것, 로드된 것 등). 따라서 `public` 속성이 설정되었을 때 `checked-changed`를 보내지 않고 대신 누군가가 체크박스를 클릭 할 때만 변경한다.

Also note that special care should be taken when working with events to prevent leaking too much information to the outside world. In general, don’t bubble events unless they are semantically meaningful. For example, changed is not a very semantically meaningful event, whereas document-opened would be. Non-semantic events can leak up and another element may accidentally handle them. Plus it makes things less explicit. Colocating the event dispatcher, and the element handling it makes relationships easier to grok. By default, custom events won't bubble out of shadow roots without the composed: true flag set, so Custom Elements using Shadow DOM are default encapsulated w/ custom events.

또한 외부 세계에 너무 많은 정보가 유출되지 않도록 이벤트와 협력 할 때는 특별히 주의를 기울여야 한다. **일반적으로 의미론적으로 의미 있는 경우가 아니라면 이벤트를 버블링 하면 안된다**. 예를 들어 변경된 내용은 의미론적으로 의미있는 이벤트가 아니지만 문서가 열리는 이벤트는 의미가 있다. 비의미론적 이벤트가 발생할 수 있고 다른 엘리먼트는 우연히 그것을 처리할 수 있다. 게다가 상황을 덜 명확하게 만든다. 이벤트 관리자를 호출하고 엘리먼트를 다루는 것이 관계를 보다 쉽게 수행할 수 있게 한다.
기본적으로 커스텀 이벤트는 `compose: true` 플래그가 없는 그림자 루트 밖으로 버블링 되지 않으므로, 그림자 DOM을 사용하는 커스텀 엘리먼트는 기본적으로 커스텀 이벤트로 캡슐화 된다.

In cases where you do need to bubble events, the element that handles the event should probably call event.stopPropagation(). Unless that element also has a good reason for letting the event continue to bubble up.
이벤트를 버블링해야 하는 경우 이벤트를 처리하는 엘리먼트가 `event.stopPropagation()`을 호출해야 한다. 그 엘리먼트가 버블을 발생시키게 하는 좋은 이유가 없는 한.

### 명령형 API보다는 선언적 API를 선호해야 한다

컴포넌트의 상태를 정의하는 데에는 항상 프로퍼티(또는 변경사항을 반영하는 애트리뷰트)를 사용하는 것이 좋다. 이는 해당 속성에 대한 변경 사항을 반영하지 않고 상태를 변경하고 적절한 이벤트를 전달하는 메소드를 피하는 것을 의미한다. 프로퍼티에 초첨을 맞춤으로써 선언적 방식으로 앱을 훨씬 쉽게 만들 수 있다.

```javascript
customDialog.open();
```

대신

```html
<custom-dialog opened>
 
// which is the same as saying...
customDialog.opened = true;
```

위의 예에서 앱의 상태는 HTML을 완전히 사용하는 것으로 추론 될 수 있지만 첫번째 예에서는 자바스크립트에서의 필수 설정 코드(특히 메소드 호출)가 필요하다. 선언적 버전은 React/Redux와 Angular2와 같은 시스템에 적합하다. 이런한 API는 DOM의 상태를 데이터 저장소의 상태와 일치 시키도록 적설한 애트리뷰트/프로퍼티를 전달할 수 있기 때문에 하향식 데이터 흐름 모델을 선호한다.

### 그림자 DOM과의 동기화 문제 방지

DOM을 관리하는 프레임워크와 라이브러리에는 컴포넌트를 렌더링 할 수 있는 시기와 DOM을 업데이트 하는 방법을 지시하는 시스템이 있는 경우가 많다. React의 가상 DOM 비교는 DOM의 스냅샷을 생성하고 컴포넌트가 상태를 업데이트 할 때마다 변경 사항을 조정하는 좋은 예다.

반면에 커스텀 엘리먼트는 HTML 파서에 의해 트리거된 라이브사이클 콜백에 대한 응답으로 DOM을 렌더링 한다. 즉, 라이브러리의 DOM 스냅샷 기능 외에서 작동할 수 있다. 커스텀 엘리먼트가 업그레이드되고 자체 DOM이 렌더링되고 라이브러리가 비교 대상이 되는 스냅샷과 일치하지 않기 때문에 동기화 문제가 발생할 수 있다.

[그림자 DOM](https://developers.google.com/web/fundamentals/getting-started/primers/shadowdom)은 커스텀 이벤트와 라이브러리가 와이어를 교차하지 않도록 보호하는 방법을 제공한다. 이는 기본적으로 커스텀 이벤트가 자체 비공개 영역으로 처리할 수 있는 자체 포함 트리 인 그림자 루트를 작성하여 페이지의 나머지 부분에서 내부 DOM 상태를 가려낸다. 매일같이 다루는 네이티브 엘리먼트 중 많은 부분(input, video, etc)은 그림자 DOM을 사용하여 내부 구조를 캡슐화 한다.

![](https://cdn-images-1.medium.com/max/800/0*Y6T-ArphscSOsDnw.png)

> 이를 보려면 크롬 개발자 도구의 설정으로 이동하여 "Show user agent Shadow DOM"을 선택하면 된다.

커스텀 엘리먼트에 그림자 DOM을 추가하는 것은 매우 쉽다.

```javascript
class XFoo extends HTMLElement {  
  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
  }
  connectedCallback() {
    this.shadowRoot.innerHTML = `<p>Hello from x-foo</p>`;
  }
}
window.customElements.define('x-foo', XFoo);
```

또는 마크업에 `<template>` 엘리먼트를 사용하는 것을 선호하는 경우

```html
<template id=”x-foo-tmpl”>  
  <p>Hello from x-foo</p>
</template>


// elsewhere in your JavaScript...


class XFoo extends HTMLElement {  
  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
  }
  connectedCallback() {
    const tmpl = document.querySelector('#x-foo-tmpl');
    this.shadowRoot.appendChild(tmpl.content.cloneNode(true));
  }
}
window.customElements.define('x-foo', XFoo);
```

그림자 DOM을 사용하면 엘리먼트가 페이지를 관리하는 모든 프레임워크와 잠재적인 충돌을 피할 수 있으며 추가 보너스로 스타일 스코핑을 무료로 얻을 수 있다!

### 마무리

위에 나열된 패턴은 프레임워크 개발자와의 대화를 기반으로하여 시간이 지남에 따라 목록을 보완하고 추가해야 할 필요가 있다고 생각한다. 웹 컴포넌트의 생태계는 여전히 새롭기 때문에 가능한 나쁜 습관이 불타서 널리 퍼지기 전에 이러한 패턴을 탐구하기에 좋은 시기라고 생각한다. 커스텀 엘리먼트로 개발하는 경우 이러한 패턴을 한번 제공하고 새 웹 컴포넌트 카달로그에서 최종 프로젝트를 공유해야 한다. 또한 몇 가지 의견을 남겨주길 바란다! 감사 :)

...

Addy Osmani, Justin Fagnani-Bell, Jeff Cross, Rob Wormald, Sebastian Markbåge 및 Trey Shugart에게 깊은 감사드린다.
2016 년 11 월 30 일 [robdodson.me](http://robdodson.me/interoperable-custom-elements/)에서 처음 게시되었다.
