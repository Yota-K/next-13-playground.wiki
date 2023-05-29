## 従来のSSRの弱点

- 受け取ったリクエストを元にサーバ側で処理を実行するわけだが、APIサーバーの処理速度や内部の実装に問題がある場合、サーバー側での処理が遅延し、クライアントにHTMLが返却されるまでの時間が長くなってしまうという問題が発生する。
- JavaScriptのコードがロードされてからHydrate（DOMに対して必要なイベントハンドラーのアタッチする処理のこと）が行われるのですが、ロードするJavaScriptのサイズが大きい場合にHydrateまでに時間がかかる。

[Hydrateとは?](https://jp.quora.com/React%E3%81%A7%E3%81%82%E3%82%8B-Hydrate-%E3%81%A3%E3%81%A6%E4%BD%95%E3%81%A7%E3%81%97%E3%82%87%E3%81%86%E3%81%8B)

## SSR Streaming を使うと何が解決できるのか？

- サーバ側で処理が完了しないとHTMLが返却されないという問題に対応することができる。
- JSロードが終了したコンポーネントからHydrateされる（UIの操作が可能になる）

## SSR Streamingの使い方

**next.config.js**

```js
// next.config.js
module.exports = {
  // SSR Streamingを利用するための設定
 // React18のSuspenseとHTTP streamingのサポートを受けることができる
  experimental: {
    concurrentFeatures: true,
  },
}
```

React18で使用可能になったSuspenseを使うだけで、DataFetchが完了しないとHTMLが返却されないという問題に対応することができます。

```tsx
import { Suspense } from 'react';

export default function Home() {
  return (
    <Container>
      <NavBar />
      <SideBar />
      <Suspense fallback={<Spinner />}>
	<Comments />
      </Suspense>
    </Container>
  )
}
```

## 参考記事
- https://zenn.dev/shinbey/articles/8acce14b8b60e3
- https://next-blog.croud.jp/contents/MGw8m0Ulp8FueHKF5dM1