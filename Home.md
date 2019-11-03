Welcome to the act wiki!

# 問題
- [ ] `ActivityDefinition` の `component` フィールドは、 `react-hooks/rules-of-hooks` の制約により、大文字で始まっていなければならない。

# 設計上の課題

- [ ] `render` 関数の `NotFound` コンポーネントは外部から指定できるようになっていなければならない。
- [ ] `Activity` に渡されるプロパティの型は外部から指定できるようになっていなければならない。 `RouteComponentProps` と `params` が渡されることでその型を返す関数をユーザに指定させることになる。
- [ ] デコーダーは、 `params` と `query` を取得できる必要がある。
