


---
created: "2026-10-11"
tags:
  - 未理解
---

# enum

## 📌 一言でいうと

数字で保存している値に、意味のある名前を付けて扱えるようにするメソッド

DBには `0` `1` と保存しつつ、Railsの中では `draft` `published` のような名前で読み書きできる

**分類: Model(クラスの中に書く宣言)**

Modelクラスの直下に書いて、その列(カラム)の取りうる値を決める

View・Controllerではなく、データのルールを決めるModelの役割

enumは「列挙型(れっきょがた)」の略で、あらかじめ決めた選択肢の中から1つだけ選ぶ値のこと

## 📖 仕組み・役割

記事の公開状態を、`0` `1` `2` のような数字だけで管理すると、何の数字か分かりにくい

ruby

```ruby
article.status == 1 # 1 って何？
```

`enum` を使うと、数字に名前を対応させられる

ruby

```ruby
article.published? # 名前で書ける
```

DBの列には数字(`integer`)が保存されていて、Railsが「数字 ⇔ 名前」の変換をしてくれる

`enum :status, { draft: 0, published: 1, archived: 2 }` と書くと、次のものが自動で使えるようになる

|作られるもの|例|内容|
|---|---|---|
|判定メソッド|`article.draft?`|その値かどうかを `true` / `false` で返す|
|変更メソッド|`article.published!`|その値に変えて、すぐ保存する|
|スコープ|`Article.published`|その値のレコードだけを取得する|
|否定のスコープ|`Article.not_published`|その値以外のレコードを取得する|
|一覧|`Article.statuses`|名前と数字の対応表(ハッシュ)を返す|

書き方は、値の渡し方で2種類ある

|書き方|例|特徴|
|---|---|---|
|ハッシュ|`{ draft: 0, published: 1 }`|数字を自分で決める(こちらが安全)|
|配列|`[:draft, :published]`|並び順に `0` `1` ... が自動で付く|

`enum` の書き方はRailsのバージョンで変わっている

|書き方|状況|
|---|---|
|`enum :status, { draft: 0, published: 1 }`|Rails 7.0から使える新しい書き方|
|`enum status: { draft: 0, published: 1 }`|古い書き方(7.2で非推奨、8.0で削除)|

## 💻 コード例

マイグレーション(DBの列を作る)

ruby

```ruby
class AddStatusToArticles < ActiveRecord::Migration[7.1]
  def change
    # 数字で保存するので integer にする
    add_column :articles, :status, :integer, default: 0, null: false
  end
end
```

Model(`enum` を宣言する)

ruby

```ruby
class Article < ApplicationRecord
  enum :status, { draft: 0, published: 1, archived: 2 }
end
```

使い方

ruby

```ruby
article = Article.new
article.status      # => "draft"（初期値の 0 が名前で返る）
article.draft?      # => true
article.published!  # statusを published に変えて、すぐ保存する

Article.published       # 公開中の記事だけを取得する
Article.not_draft       # 下書き以外を取得する
Article.statuses        # => {"draft"=>0, "published"=>1, "archived"=>2}
```

フォームで選択肢にする(View)

erb

```erb
<%= form_with model: @article do |f| %>
  <%= f.select :status, Article.statuses.keys %>
<% end %>
```

Controllerでは、`status` を `permit` に入れて受け取る

ruby

```ruby
def article_params
  params.require(:article).permit(:title, :body, :status)
end
```

## 🎯 使用場面

- 記事の公開状態(下書き・公開・非公開)を管理するとき
- 注文の状況(受付・発送済み・完了)を管理するとき
- ユーザーの種類(一般・管理者)を分けたいとき
- 「決まった選択肢の中から1つ」という値を、読みやすいコードで扱いたいとき

## ⚠️ 注意点・よくある間違い

- 列の型は `integer` にしておく
    - 文字列(`string`)の列でも使えるが、基本は `integer`
- 配列で書くと、並び順が数字になる
    - あとから途中に値を足したり、並びを変えたりすると、保存済みのデータの意味がずれる
    - ハッシュで、数字を自分で決めておくほうが安全
- 定義にない値を代入すると `ArgumentError` になる
    - 例：`article.status = "foo"`
    - フォームから送られた不正な値でも起きるので、`select` の選択肢は `Article.statuses.keys` から作る
- `article.published!` は、変更と同時に保存される
    - 保存せずに値だけ変えたいときは、`article.status = :published` を使う
- 同じModelの中で、別の `enum` と値の名前が重なるとエラーになる
    - 例：`status` にも `kind` にも `draft` があると、メソッド名が衝突する
    - `prefix: true` を付けると、`status_draft?` のように属性名が前に付いて避けられる
- 作られるスコープの名前が、すでにあるメソッド名と重なるとエラーになる
    - Modelに元からあるメソッド名を、値の名前にしない
- 画面に出る名前は、英語のまま(`draft` など)
    - 日本語で表示したいときは、ロケールファイルなどで自分で対応表を作る
- `where` では、名前でも数字でも探せる
    - `Article.where(status: :published)` のように名前で書くほうが読みやすい
- `Article.where(status: "published")` のように文字列でも探せるが、`Article.published` を使うほうが短くて読みやすい

## 🔗 関連する知識

- [[Model]]
- [[ActiveRecord]]
- [[scope]]
- [[migration]]
- [[integer]]
- [[form_with]]
- [[select]]
- [[params]]
- [[permit]]
- [[validation]]

## 💡 自分がつまずいたところ

学習時に確認しておきたいポイント

- DBには数字、Railsの中では名前、という二重の扱いになる理由
- ハッシュと配列で書くとき、何が違うのか
- `published?` `published!` `Article.published` の違い
- `published!` が保存まで行ってしまう理由
- フォームの選択肢を、どうやって `enum` から作るのか
- `enum status:` の古い書き方と、新しい書き方の違い

## ✅ 理解度チェック

- [ ] 自分の言葉で説明できる
- [ ] コードを読んで理解できる
- [ ] 自分でコードを書ける

## 🔄 復習メモ

### Q1. `enum` は何をするメソッド？

数字で保存している値に名前を付けて、Railsの中では名前で扱えるようにするメソッド

### Q2. `enum` はどこに書く？

Modelのクラスの直下に書く

### Q3. `enum :status, { draft: 0, published: 1 }` を書くと、何が使えるようになる？

`article.published?`(判定)、`article.published!`(変更して保存)、`Article.published`(スコープ)、`Article.statuses`(対応表)など

### Q4. `published?` と `published!` の違いは？

`published?` は、その値かどうかを調べるだけ

`published!` は、その値に変えて、すぐ保存する

### Q5. `enum` の列は、DBではどんな型にする？

基本は `integer`

### Q6. 配列で書くより、ハッシュで書くほうが安全なのはなぜ？

配列は並び順で数字が決まるので、あとから並びを変えたり値を足したりすると、保存済みの数字の意味がずれるため