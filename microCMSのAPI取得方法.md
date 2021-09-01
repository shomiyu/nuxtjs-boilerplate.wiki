## nuxt-microcms-moduleでのAPI取得方法

API取得までの設定は公式サイトで確認する。

[nuxt-microcms-module - npm](https://www.npmjs.com/package/nuxt-microcms-module)<br>
[microCMSのNuxt.js用モジュールを公開しました - microCMS](https://blog.microcms.io/nuxt-microcms-module/)

## テンプレート

```javascript
export default {
  async asyncData({ $microcms }) {
    const hoge = await $microcms.get({
      endpoint: 'hoge',
    })
    const fuga = await $microcms.get({
      endpoint: 'fuga',
    })
    return {
      hoge,
      fuga,
    }
  },
}
```