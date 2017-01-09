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

프레임워크가 애트리뷰트 보다 프로퍼티에 설정하는 것을 선호하는 이유 중 하나는 애트리뷰트가 문자열 값만 전달할 수 있는 반면 많은 프레임워크는 배열이나 객체와 같이 더 복잡한 데이터를 전달해야 하기 때문이다. 애트리뷰트로 복잡한 데이터를 전달하려면 데이터를 JSON 문자열로 직렬화한 후 애트리뷰트에 값을 설정한 다음 다른쪽에서 JSON을 파싱하여 다시 객체로 변환해야 한다. 모든 것에 프로퍼티를 사용하면 이러한 추가 작업을 피할 수 있다. 이것은 또한 애트리뷰트에서 또 다른 애트리뷰트로 데이터를 선언적으로 직렬화/비직렬화 하는 표준 기반 방식의 필요성을 강조한다. 오늘날 라이브러리는 이러한 한계를 JSX나 데이터 바인딩을 통해 해결해야하지만 복잡한 데이터를 선언적으로 전달하는 방법에 합의하면 플랫폼에 큰 도움이 된다.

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

최근에 이 패턴을 보여주었을 때 어떤 사람이 프로퍼티 설정자 내부에서 이벤트를 전달하는 것이 더 좋은지에 대해 물었다. 예를 들어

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
일부 이벤트가 엘리먼트에 작용할 때만 이벤트가 전달되는 것 처럼 보인다(예: 클릭한 것, 입력한 것, 로드된 것 등). 따라서 `public` 프로퍼티가 설정
이벤트가 전달되는 것은