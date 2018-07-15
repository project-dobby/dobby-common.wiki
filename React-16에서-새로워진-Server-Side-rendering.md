## React 16에서 새로워진 Server-Side rendering

* React 16 SSR의 배열, 퍼포먼스, streaming 와 같은 새로운 피쳐들을 소개해줄게. 🎉🎉🎉
* 다른 업데이트 내역도 많지만 (대부분 Fiber rewrite 같은 것들..)  
  개인적으로는 server-side rendering 개선에 신났음..

### React 15의 SSR 렌더링
* SSR을 위해서는 Express, Hapi 또는 Koa와 같은 Node 기반의 서버가 필요해.  
* 그리고 `renderToString` 이라는 메서드를 불러서  
  root 컴포넌트를 string으로 렌더링하게 되지.
* 이 string을 페이지 응답으로 쓰게 됨:
```js
// using Express
import { renderToString } from "react-dom/server"
import MyPage from "./MyPage"
app.get("/", (req, res) => {
  res.write("<!DOCTYPE html><html><head><title>My Page</title></head><body>");
  res.write("<div id='content'>");  
  res.write(renderToString(<MyPage/>));
  res.write("</div></body></html>");
  res.end();
});
```
* 그러고 클라이언트 부트스트랩 코드에서는,  
  클라이언트 사이드 렌더러에게 
  서버에서 만든 HTML을 그리기 위해서 `render()` 메서드를 위해서 
   "rehydrate"를 하라고 한다.
* 여기서 `render()` 메서드는 클라이언트 사이드에서 사용하는.. 바로 그 메서드이다.
```js
import { render } from "react-dom"
import MyPage from "./MyPage"
render(<MyPage/>, document.getElementById("content"));
```
* 만약 제대로 했다면, 클라이언트 사이드 렌더러는 DOM을 업데이트 하지 않고,
  서버에서 생성한 HTML을 사용하게 될 것이다.

### 그럼 React 16에서는 SSR이 어떻게 동작하는데?

#### React 16은 이전 버전과 호환이 됨
* React 팀은 이전 버전과 호환에 대한 강한 의지를 보였다.
* 그래서 deprecate 워닝없이 React 15의 코드를 실행 할 수 있다.  

#### `render()`가 `hydrate()`가 되었어요.
* React 15에서 16으로 SSR 코드를 업그레이드 하면,  
  브라우저에서 아래와 같은 워닝을 만날 수 있을 것이다:
```
Yet another helpful React warning. render() is now hydrate()!
```
* 이 말은 즉, React 16에서 클라이언트 사이드에서 렌더링 하는 메서드가 2개로 나뉘었다는 것을 말한다.
   * `render()`와 `hydrate()`
* 만약 클라이언트 사이드에서만 렌더링하려면, `render()`를, 서버사이드에서 렌더한 마크업을 렌더링하기 위해선 `hydrate()`를 사용한다.
* React가 하위호환을 하기 위해서, render()가 여전히 서버사이드에서 렌더링한 마크업을 렌더하긴 한다.
* 하지만.. React 17의 워닝을 대비하기 위해서 `hydrate`를 요청하는 것이 좋겠져?
```js
import { hydrate } from "react-dom"
import MyPage from "./MyPage"
hydrate(<MyPage/>, document.getElementById("content"));
```

#### React 16에선 배열, 문자열, 숫자를 다룰 수 있다.
* React 15에선 컴포넌트 렌더링 메서드는 언제나 하나의 React 엘리먼트를 반환했다.
* React 16에서는 클라이언트 사이드 렌더러가 컴포넌트 대신 문자열, 숫자, 엘리먼트의 배열을 return 할 수 있게 되었다.
* 그래서 서버렌더 컴포넌트도 이렇게 사용할 수 있게 되었다:
* 엘리먼트 배열
```js
class MyArrayComponent extends React.Component {
  render() {
    return [
      <div key="1">first element</div>, 
      <div key="2">second element</div>
    ];
  }
}
```
* 문자열
```js
class MyStringComponent extends React.Component {
  render() {
    return "hey there";
  }
}
```
* 숫자
```
class MyNumberComponent extends React.Component {
  render() {
    return 2;
  }
}
```
* `renderToString` 메서드를 사용해도 문자열, 숫자열, 컴포넌트 배열을 보낼 수 있다.
```js
res.write(renderToString([
      <div key="1">first element</div>, 
      <div key="2">second element</div>
    ]));

// it’s not entirely clear why you would do this, but it works!
res.write(renderToString("hey there"));
res.write(renderToString(2));
```
* 이렇게하면 React 구성 요소 트리에 div와 span이 제거되어  
   HTML 문서 크기가 전체적으로 작아진다.

#### React 16은 더 효과적인 HTML을 생산한다.
* 작은 HTML 도큐먼트 사이즈를 말하자면,  
  React 16은 생성된 HTML에서 SSR 오버헤드를 근본적으로 줄인다.
* React 15에서 SSR 도큐먼트의 각 HTML 엘리먼트는,  
  `data-reactid` 애트리 뷰트를 가졌고,  
  순차적으로 증가하는 ID를 값으로 가지게 되었다.
* 그리고 text 노드는 가끔 react-text와 ID로 둘러 쌓이게 된다...
```js
renderToString(
  <div>
    This is some <span>server-generated</span> <span>HTML.</span>
  </div>
);
```
* React 15에서 이 코드는 HTML을 만드는데... 요렇게 생겼다:
```js
<div data-reactroot="" data-reactid="1" 
    data-react-checksum="122239856">
  <!-- react-text: 2 -->This is some <!-- /react-text -->
  <span data-reactid="3">server-generated</span>
  <!-- react-text: 4--> <!-- /react-text -->
  <span data-reactid="5">HTML.</span>
</div>
```
* React 16에서는 마크업에서 모든 id가 제거되었고,  
  같은 코드에 대한 HTML은 이렇게 간단해졌다.  
```js
<div data-reactroot="">
  This is some <span>server-generated</span> <span>HTML.</span>
</div>
```
* 좀 더 읽기 깔끔하고 쉽겠쪄? Yay!

#### React 16에서는 비표준 DOM 속성을 허용한다.
* React 15에서는 DOM 렌더러는 HTML엘리먼트 속성에 대해서 엄격했다.
* 그리고 비표준 HTML 속성은 없애버렸다.
* React 16에서는 클라이언트, 서버 렌더러 모두 비표준 속성을 HTML 엘리먼트에 추가할 수 있게되었다.

#### React 16 SSR은 Error Boundary 또는 Protals 은 지원하지 않는다.
* React 16 클라이언트 사이드 렌더러에 `Error Boundary`와 `Portal`이라는 새로운 피쳐가 추가되었다.
* 하지만.. `error boundary`는 서버의 에러를 잡진 못한다.
* Portal API역시 DOM 노드를 요구하기 때문에, 서버에선 사용하지 못할 것이다.

#### React 16 
React 16 Performs Less Strict Client-Side Checking
When you rehydrate markup on the client-side in React 15, ReactDOM.render() performs a character-for-character comparison with the server-generated markup. If for any reason there’s a mismatch, React raises a warning in development mode and replaces the entire tree of server-generated markup with HTML that has been generated on the client.

In React 16, though, the client-side renderer uses a different algorithm to check that the server-generated markup is correct. It’s a bit more lenient than React 15; for example, it doesn’t require that the server-generated markup have attributes in the same order as they would be in on the client side. And when the client-side renderer in React 16 detects a markup mismatch, it only attempts to change the HTML subtree that doesn’t match, rather than the entire HTML tree.

Generally, this change shouldn’t have much effect for end users, except for one fact: React 16 doesn’t fix mismatched SSR-generated HTML attributes when you call ReactDOM.render()/hydrate(). This performance optimization means that you will need to make extra sure that you fix any markup mismatch warnings you see in your app in development mode.

React 16 Doesn’t Need To Be Compiled For Best Performance
In React 15, if you used SSR straight out of the box, performance was less than optimal, even in production mode. This is because there are a lot of great developer warnings and hints in React, and each of those warnings looks something like this:

if (process.env.NODE_ENV !== "production") {
  // check some stuff and output great developer
  // warnings here.
}
Unfortunately, it turns out that process.env is not a normal JavaScript object, and it is quite expensive to get a value out of it. So even when the value of NODE_ENV is set to production, just checking the environment variable so frequently adds a significant amount of time to server rendering.

To solve this problem in React 15, you have to compile your SSR code to remove references to process.env, using something like Webpack’s Environment Plugin, or Babel’s transform-inline-environment-variables plugin. In my experience, though, a lot of folks don’t compile their server-side code, and they get significantly worse SSR performance as a result.

In React 16, this problem has been solved. There is only one call to check process.env.NODE_ENV at the very beginning of React 16, so there’s no need to compile your SSR code for best performance. You get best performance right out of the box.

React 16 Is Also Just Faster
Speaking of performance, folks who use React server-side rendering in production often complain that large documents render slowly, even with every best practice in place*.

So, I’m very happy to report that some of the preliminary testing I’ve done shows dramatic speed ups in server-side rendering in React 16, across multiple different versions of Node:


React 16 renders on the server faster than React 15
When comparing against React 15 with process.env compiled out, there’s about a 2.4x improvement in Node 4, about a 3x performance improvement in Node 6, and a full 3.8x improvement in the new Node 8.4 release. And if you compare against React 15 without compilation, React 16 has a full order of magnitude gain in SSR in the latest version of Node!

Why is React 16 SSR so much faster than React 15? Well, in React 15, the server and client rendering paths were more or less the same code. This meant that all of the data structures needed to maintain a virtual DOM were being set up when server rendering, even though that vDOM was thrown away as soon as the call to renderToString returned. This meant there was a lot of wasted work on the server render path.

In React 16, though, the core team rewrote the server renderer from scratch, and it doesn’t do any vDOM work at all. This means it can be much, much faster.

Now, a caveat: the test I made just generates a giant tree of <span>s with one very simple recursive React component. This means that it is a very synthetic benchmark and almost certainly doesn’t reflect real-world use. If you have a bunch of complex render methods in your components that take up a lot of CPU cycles, for example, there’s nothing React 16 can do to make that faster. So while I absolutely expect to see React SSR times get significantly better with the move to 16, I don’t expect you will see a 3x improvement in your real world app. Anecdotally, I’ve heard from some early adopters that they are seeing about a 1.3x speedup. The best way to find out in your app is to test it out and see!

React 16 Supports Streaming
Last but certainly not least, React 16 now supports rendering directly to a Node stream.

Rendering to a stream can reduce the time to first byte (TTFB) for your content, sending the beginning of the document down the wire to the browser before the next part of the document has even been generated. All major browsers will start parsing and rendering the document earlier when the content is streamed from the server this way.

The other great thing that you get from rendering to a stream is the ability to respond to backpressure. In practical terms, this means that if the network is backed up and can’t accept more bytes, the renderer gets a signal and pauses rendering until the clog has cleared up. This means that your server uses less memory and is more responsive to I/O conditions, both of which can help your server stay up in challenging conditions.

To use React 16’s render to stream, you need to call one of two new methods on react-dom/server: renderToNodeStream or renderToStaticNodeStream, which correspond to renderToString and renderToStaticMarkup, respectively. Instead of returning a string, these new methods return a Readable, the Node Stream class used for objects that emit a stream of bytes.

When you receive the Readable stream back from renderTo(Static)NodeStream, it is in paused mode, and no rendering has happened yet. Rendering only starts if you call read or, more likely, pipe the Readable to a Writable stream. Most Node web frameworks have a response object that inherits from Writable, so you can generally just pipe the Readable to the response.

As an example, the Express example from above could be rewritten with streaming like this:

// using Express
import { renderToNodeStream } from "react-dom/server"
import MyPage from "./MyPage"
app.get("/", (req, res) => {
  res.write("<!DOCTYPE html><html><head><title>My Page</title></head><body>");
  res.write("<div id='content'>"); 
  const stream = renderToNodeStream(<MyPage/>);
  stream.pipe(res, { end: false });
  stream.on('end', () => {
    res.write("</div></body></html>");
    res.end();
  });
});
Note that when we pipe to the response object, we have to include the optional argument{ end: false } to tell the stream not to automatically end the response when the renderer finishes. This allows us to finish up the HTML body and end the response ourselves once the stream has been fully written to the response.

Streaming Has Some Gotchas
While rendering to a stream should be an upgrade in most scenarios, there are some current SSR patterns that don’t work well with streaming.

Generally, any pattern that uses the server render pass to generate markup that needs to be added to the document before the SSR-ed chunk will be fundamentally incompatible with streaming. Some examples of this are frameworks that dynamically determine which CSS to add to the page in a preceding <style> tag, or frameworks that add elements to the document <head> while rendering. If you use these kinds of frameworks, you’ll probably have to stick with string rendering.

Another pattern that does not yet work in React 16 is embedding calls to renderToNodeStream into component trees. In React 15, it is fairly typical to use renderToStaticMarkup to generate the page template and embed calls to renderToString to generate dynamic content, like so:

res.write("<!DOCTYPE html>");
res.write(renderToStaticMarkup(
  <html>
    <head>
      <title>My Page</title>
    </head>
    <body>
      <div id="content">
        { renderToString(<MyPage/>) }
      </div>
    </body>
  </html>);
If you replace these render calls with their streaming counterparts, though, this code will stop working, because it is not yet possible for a Readable stream (which is returned from renderToNodeStream) to be embedded as an element in a component. I’m hoping this gets added in later, however!

That’s It!
So those are the major SSR changes in React 16; I hope you are as excited about them as I am.

Before I wrap up, I want to give my heartfelt thanks to all the members of the React core team who have worked on making server-side rendering a first class part of the React ecosystem. This group includes (but is by no means limited to) Jim Sproch, Sophie Alpert, Tom Occhino, Sebastian Markbåge, Dan Abramov, and Dominic Gannaway. Thank you, thank you, thank you!

Now: let’s get out there and server render some HTML!

Thanks to Sunil Pai, Dan Abramov, Alec Flett, Swarup Karavadi, Helen Weng, and Dan Fabulich for reviewing this article.

P.S. I spoke at React Boston on September 23rd about these topics, along with some musings about where we could go next with server-side rendering post-React 16. If you’d like to see that talk, it’s in the archived event livestream here. If you’d like to skip the content that’s in this article and watch just the ideas for the future of SSR, click here.

*Speaking of which: please, please, please make sure you always set NODE_ENV to production when using React SSR in production!