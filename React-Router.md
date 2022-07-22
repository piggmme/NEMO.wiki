[React Router 공식 문서](https://reactrouter.com/)를 읽으며 이해한 내용과 사용 방식에 대해 정리한 글입니다.

## React Router 이란?

[공식 문서](https://reactrouter.com/docs/en/v6/getting-started/concepts)에 따르면 등장하게 배경은 다음과 같습니다.

과거 서버 사이드 렌더링(SSR)방식의 사이트(자바스크립트 없는 HTML)는 유저가 링크를 클릭할 때 마다 브라우저가 서버에게 매번 요청을 보내는 방식이였습니다.
따라서 매번 새로운 HTML 문서를 불러오고 렌더링 하기 때문에 화면이 깜빡 거리면서 비효율적인 렌더링과 데이터 fetch가 발생하게 되었습니다.

이런 단점들을 보완하기 위해 클라이언트 사이드 렌더링(CSR) 방식이 대두되었고, 리액트 라이브러리가 탄생하게 됩니다.

하지만 한 페이지에서 AJAX를 통해 동적으로 데이터를 받아와 필요한 부분만 변경하는 방식은 사용자가 페이지 이동을 하더라도 URL이 변경되지 않습니다. 어차피 한 화면에서 내용물들을 갈아 끼워주면서 보여주었으니까, URL이 변경되어 새로운 HTML을 가져올 필요가 없었기 때문입니다.

하지만 이는 동일한 하나의 URL로 동작하기 때문에 SEO 이슈가 발생하게 됩니다. 또한 history 관리가 되지 않아 사용자가 뒤로 가기나 앞으로 가기처럼 히스토리 관리가 되면서 페이지 이동이 가능할 것이라는 기대에 미치지 못하게 되었습니다.

> 리액트 라우터는 클라이언트 사이드에서 히스토리를 관리할 수 있는 기능을 제공함으로 위에서 언급한 SEO 및 다른 이슈들을 해결하였습니다. 
이제 개발자가 브라우저 history stack을 프로그래밍 방식으로 조작하면서 서버에 요청하는 기본 동작 없이 URL을 변경할 수 있습니다.

## 히스토리를 기록하는 `<Router>`

`<Router>`는 페이지 히스토리 정보를 스스로 기록해줍니다. URL이 변경되면 상태를 업데이트하고 페이지에 맞는 새로운 UI를 그릴 수 있습니다.

## 상태를 기록하는 객체, `location`

브라우저에서도 물론 `window.location` 객체로 위치 정보를 관리합니다.

> 리액트 라우터에서는 이보다 더 간단하고 유용한 `location` 객체를 통해 히스토리를 관리합니다.

```js
{
  pathname: "/bbq/pig-pickins",
  search: "?campaign=instagram",
  hash: "#menu",
  state: null,
  key: "aefz24ie"
}
```

`pathname`, `search`, `hash` : 이 세개는 `window.location` 에서도 제공하고 있습니다.

`state`, `key` : 이건 리액트 라우터에서 특별하게 관리하는 데이터입니다.


### `location.pathname`

`pathname`은 origin 다음에 오는 URL 의 일부입니다.
`https://example.com/event/detail` 에서 pathname은 `/event/detail` 이 해당됩니다.

### `location.search`

리액트 라우터에서 `search` 는 보통 다음과 같은 용어로 불리곤 합니다.

- location search
- search params
- URL search params
- query string

표준 빌트인 객체 중 Web API에서 제공하는 [URLSearchParams](https://reactrouter.com/docs/en/v6/getting-started/concepts) 를 사용해서 `location.search` 에서 key와 value를 꺼내올 수 있습니다.

### `location.hash`

URL에 있는 Hash는 현재 페이지에서 스크롤 위치를 가리킵니다. 과거에 `window.history.pushState` API 가 없었을 때는 개발자가 클라이언트에서 라우팅을 하기 위한 유일한 방법이었습니다.

> 여기서 클라이언트 사이드 라우팅이란, 서버 요청 없이 URL을 변경하는 것을 말합니다.

### `location.state`

`location.hash` 나 `location.search`처럼 URL에 특정 값을 넣는 것 대신에, `location.state`를 사용하면 개발자만 알 수 있는 URL의 숨겨징 정보를 관리할 수 있습니다.

- 사용자가 어디서 왔는지 다음 페이지에 알리고 UI를 분기처리 할 수 있습니다.
- 다음 페이지에게 부분 데이터를 전송해서 즉시 렌더링하고, 나중에 나머지 데이터를 가지고 올 수 있습니다.

state 정보를 담는 방법은 다음처럼 두 가지(`<Link>`, `useNavigate`) 입니다.

```js
<Link to="/pins/123" state={{ fromDashboard: true }} />;

let navigate = useNavigate();
navigate("/users/123", { state: partialUser });
```

state는 `useLocation`을 통해 사용할 수 있습니다.
```js
let location = useLocation();
location.state;
```

> 주의! state 정보는 직렬화 되어 문자열로 바뀌게 됩니다. 데이터를 사용하기 위해서는 역직렬화가 필요합니다.

### `location.key`

각 위치에서는 특별한 key를 가지고 있습니다.
key는 위치 기반 스크롤 관리, 클라이언트 데이터 캐싱 등에 사용될 수 있습니다.

## location을 매칭하는 방법


