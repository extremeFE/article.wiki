https://jakearchibald.com/2016/fun-hacks-faster-content/?utm_source=frontendfocus&utm_medium=email


보다 빠른 컨텐츠 로딩을 위한 재미있는 핵

몇주전 히드로 공항에서 이륙 전에 약간의 작업을 마무리하던 중 Github 사이트 성능에 이상한 점을 발견했다. 링크를 단순히 클릭해서 여는 것 보다 새 창에서 여는 것이 더 빨랐다. 다음은 그 당시 찍은 동영상이다.

[![](http://img.youtube.com/vi/4zG0AZRZD6Q/0.jpg)](https://www.youtube.com/watch?v=4zG0AZRZD6Q&feature=youtu.be)

여기에서 링크를 클릭 한 다음 동일한 링크를 새로운 탭에 붙여 넣는다. 새 탭의 페이지는 늦게 시작 되었지만 더 빨리 렌더링 된다.

### 있는 그대로 보여줘라
![network_500](https://cloud.githubusercontent.com/assets/2888775/21722492/3cb27e7e-d470-11e6-987c-42664564fa9f.gif)

페이지를 로드하면 브라우저는 네트워크 스트림을 가져와서 HTML 파서로 파이프하고 HTML파서는 문서에 파이프 된다. 즉, 페이지가 다운로드 될 때 점진적으로 렌더링 될 수 있다. 페이지는 100k일 수 있지만 20k만 수신하면 유용한 컨텐츠를 렌더링 할 수 있다.

이것은 구식 브라우저에서 부터 동작했던 훌륭한 기능이지만 개발자로서 종종 멀리했다. 대부분의 로딩 타임 성능에 대한 조언은 "있는 그대로 보여줘라" 이다.
사용자에게 어떤 것을 보여줄 때에는 모든 것이 준비될 때 까지 기다리면 안된다.

GitHub는 성능을 고려해 페이지를 서버 렌더링 한다. 그러나 동일한 탭에서 탐색하는 경우 자바스크립트를 사용하여 다음과 같이 완전히 재구현 한다.

```javascript
// ...브라우저 탐색을 다시 구현하는 많은 코드들...
const response = await fetch('page-data.inc');
const html = await response.text();
document.querySelector('.content').innerHTML = html;
// ...브라우저 탐색을 재구현 하기 위해 더 많은 코드를 로드...
```

이경우 `page-data.inc`가 다운로드 되어야만 다음을 진행할 수 있다.
서버에서 렌더링된 버전은 이런 식으로 컨텐츠를 쌓아두지 않고 스트림을 하여 더 빠르게 만든다.
GitHub의 클라이언트측의 렌더링의 경우 이 작업을 느리게 하기 위해 많은 자바스크립트로 작성했다.

여기에서는 GitHub을 예제로 사용하고 있지만 이 안티 패턴은 거의 모든 SPA(single-page-app)에서 사용하고 있다.

페이지의 내용을 전환하면 몇 가지 이점이 생길 수 있다. 특히 무거운 스크립트가 있는 경우에는 JS를 모두 다시 평가하지 않고도 내용을 업데이트 할 수 있다. 그러나 스트리밍의 이점을 잃지 않고 그렇게 할 수 있을까? 자바스크립트는 스트리밍 파서에 엑세스 할 수 없다고 종종 말했다. 그러나 어느 정도 가능 할 수 도...

### iframe과 document.write을 사용하여 성능 개선하기

컨텐츠를 빠르게 하는 핵은 `<iframe>`과 관련이 있으며 `<iframe>`과 `document.write()`를 사용하여 페이지에 컨텐츠를 스트리밍 할 수 있다.
```javascript
// Create an iframe:
const iframe = document.createElement('iframe');

// Put it in the document (but hidden):
iframe.style.display = 'none';
document.body.appendChild(iframe);

// Wait for the iframe to be ready:
iframe.onload = () => {
  // Ignore further load events:
  iframe.onload = null;

  // Write a dummy tag:
  iframe.contentDocument.write('<streaming-element>');

  // Get a reference to that element:
  const streamingElement = iframe.contentDocument.querySelector('streaming-element');

  // Pull it out of the iframe & into the parent document:
  document.body.appendChild(streamingElement);

  // Write some more content - this should be done async:
  iframe.contentDocument.write('<p>Hello!</p>');

  // Keep writing content like above, and then when we're done:
  iframe.contentDocument.write('</streaming-element>');
  iframe.contentDocument.close();
};

// Initialise the iframe
iframe.src = '';
```

`<p>Hello!</p>`는 iframe에 작성 되었지만 부모 문서에 나타난다! 이는 [파서](https://html.spec.whatwg.org/multipage/syntax.html#parsing)가 새로 생성된 엘리먼트가 [열린 엘리먼트의 스택](https://html.spec.whatwg.org/multipage/syntax.html#stack-of-open-elements)을 유지 관리하기 때문이다. `<streaming-element>`를 옮긴다고 해도 상관 없이 동작한다.

또한 이 기술은 `innerHTML`보다 표준 페이지 로딩 파서에 훨씬 더 가깝게 HTML을 처리한다.

이제는 서버에서 HTML 컨텐츠를 스트림 하고 각 부분이 도착할 때 `iframe.contentDocument.write()`를 호출하면 된다. 스트리밍은 `fetch()`를 사용하는 것이 정말 효율적이지만 사파리(Safari) 지원을 위해 [XHR을 조작](https://github.com/jakearchibald/streaming-html/blob/master/streaming-iframe.js)하여 사용할 것이다.

GitHub에 비교할 수 있는 작은 [데모](https://jakearchibald.github.io/streaming-html/)를 만들었으며, 여기에 3G 연결을 기반으로 한 결과가 있다.

![image](https://cloud.githubusercontent.com/assets/2888775/21754691/8a51773c-d648-11e6-8188-35fce32c4d53.png)
[**원시 테스트 데이터**](https://www.webpagetest.org/video/compare.php?tests=161206_N2_FJG-r,161206_JP_FPV-r:5-c:0)

iframe을 통해 컨텐츠를 스트리밍 하면 컨텐츠가 **1.5초 빨리 표시**된다. 또한 아바타(데모 좌측에 위치한 이미지)는 0.5초 더 빨리 로드를 완료한다.(스트리밍은 브라우저가 이전에 검색한 것을 의미하므로 컨텐츠와 병렬로 다운로드 할 수 있음)

위의 내용은 서버가 HTML을 제공하기 때문에 GitHub에서 동작한다. 그러나 DOM 자체의 표현을 관리하고자 하는 프레임워크를 사용한다면 아마도 어려움에 처하게 될 것이다. 이 경우에는 덜 좋은 대안이 있다.

### 줄 바꿈으로 구분된 JSON (newline-delimited JSON)

많은 사이트가 JSON으로 동적 업데이트를 제공한다. 유감스럽게도 JSON은 스트리밍 친화적인 형식이 아니다. [스트리밍 JSON 파서가](https://github.com/creationix/jsonparse) 있지만, 사용하기 쉽지 않다.

따라서 JSON 덩어리를 전달하는 대신

```javascript
{
  "Comments": [
    {"author": "Alex", "body": "…"},
    {"author": "Jake", "body": "…"}
  ]
}
```

각 라인 별로 JSON 객체를 전달한다.

```javascript
{"author": "Alex", "body": "…"}
{"author": "Jake", "body": "…"}
```

이를 "줄 바꿈으로 구분된 JSON(newline-delimited JSON)"이라고 하며 [일종의 표준](http://specs.okfnlabs.org/ndjson/)이 있다. 위의 줄 바꿈으로 구분된 JSON 파서를 작성하는 것이 JSON 객체를 사용하는 것 보다 훨씬 간단하다. 2017년 언젠가에는 이를 일련의 구성 가능한 변형 스트림으로 표현할 수 있을 것이다.
```javascript
const response = await fetch('comments.ndjson');
const comments = response.body
  // From bytes to text:
  .pipeThrough(new TextDecoder())
  // Buffer until newlines:
  .pipeThrough(splitStream('\n'))
  // Parse chunks as JSON:
  .pipeThrough(parseJSON());

for await (const comment of comments) {
  // Process each comment and add it to the page:
  // (via whatever template or VDOM you're using)
  addCommentToPage(comment);
}
```
여기서 `splitStream`과 `parseJSON`은 [재사용 가능한 변환 스트림](https://gist.github.com/jakearchibald/c2052ef298459355963b8cfb79c71d1c)이다. 그러나 그동안에는 브라우저 호환성을 극대화 하기 위해 [XHR을 조작해](https://github.com/jakearchibald/streaming-html/blob/master/xhr-ndjson.js) 사용할 수 있다.

반복되는 얘기지만, 두 가지를 비교할 수 있는 [데모](https://jakearchibald.github.io/streaming-html/)를 만들었고 여기에 3G 결과가 있다.
![33d69aaa-d656-11e6-9236-49ab565e22db](https://cloud.githubusercontent.com/assets/2888775/21755735/99ccf4d0-d65b-11e6-8998-bef785652bc6.png)
[**원시 테스트 데이터**](https://www.webpagetest.org/video/compare.php?tests=161206_N2_FJG-r,161206_JP_FPV-r:5-c:0)

보통 JSON과 비교하여 ND-JSON은 iframe 사용 만큼 빠르지는 않지만 1.5초 빨리 컨텐츠를 가져온다. 엘리먼트를 만들기 전에 JSON 객체를 기다려야 하는데 JSON객체가 큰 경우에는 스트리밍이 중단될 수 있다.

### 성급하게 SPA(Single Page App)를 적용하지 말자

앞서 언급했듯이 GitHub는 성능 문제를 만드는데 많은 코드를 작성했다. 클라이언트에서 탐색을 다시 구현하는 것은 어려운 일이며 페이지의 상당 부분을 변경하는 경우에는 가치가 없을 수 도 있다.

성능 개선을 위한 지금까지의 노력을 [단순한 브라우저 탐색](https://jakearchibald.github.io/streaming-html/)과 비교한다면,
![603d125c-d658-11e6-9d89-33a58d30569e](https://cloud.githubusercontent.com/assets/2888775/21755736/99d30e60-d65b-11e6-85cd-9820fa8d132b.png)
[**원시 테스트 데이터**](https://www.webpagetest.org/video/compare.php?tests=161206_N2_FJG-r,161206_JP_FPV-r:5-c:0)

서버 렌더링 페이지에 대한 단순한 자바스크립트 없는 브라우저 탐색은 대충봐도 빠르다. 테스트 페이지는 댓글 목록을 제외하고는 정말 간단하다. 페이지간에 반복되는 복잡한 컨텐츠가 많은 경우(기본적으로는 끔찍한 광고 스크립트를 의미함) 이득이 다를 수 있어도 항상 테스트 해야한다! 많은 코드 작성으로 아주 적은 이점을 얻을 수도 있겠지만 되려 더 느려질 수 도 있다.