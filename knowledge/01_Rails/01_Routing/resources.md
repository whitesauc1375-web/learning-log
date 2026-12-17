

## 📌 一言でいうと

1つのリソース(記事・ユーザーなど)に必要なルーティングを、1行でまとめて作ってくれるメソッド

`resources :articles` と書くだけで、一覧・詳細・新規作成・編集・削除などの7つのURLが一度に用意される

**分類: ルーティング(`config/routes.rb`)**

View・Controller・Modelの3つのどれでもなく、リクエストを受けてどのControllerのどのアクションに渡すかを決める部分

役割としてはControllerの手前にあたるので、強いて分けるならController側の設定

## 📖 仕組み・役割

ルーティングは、「このURLに、このHTTPメソッドでアクセスが来たら、このControllerのこのアクションを動かす」という対応表

`resources` を使わずに1つずつ書くと、記事の機能だけで7行必要になる

ruby

```ruby
get    "/articles",          to: "articles#index"
get    "/articles/new",      to: "articles#new"
post   "/articles",          to: "articles#create"
get    "/articles/:id",      to: "articles#show"
get    "/articles/:id/edit", to: "articles#edit"
patch  "/articles/:id",      to: "articles#update"
delete "/articles/:id",      to: "articles#destroy"
```

`resources :articles` の1行で、上と同じ7つのルートが作られる

|アクション|HTTPメソッド|URL|ルートヘルパー|役割|
|---|---|---|---|---|
|index|GET|/articles|articles_path|一覧を表示する|
|show|GET|/articles/:id|article_path(id)|1件を表示する|
|new|GET|/articles/new|new_article_path|新規作成フォームを表示する|
|create|POST|/articles|articles_path|新規作成を実行する|
|edit|GET|/articles/:id/edit|edit_article_path(id)|編集フォームを表示する|
|update|PATCH/PUT|/articles/:id|article_path(id)|更新を実行する|
|destroy|DELETE|/articles/:id|article_path(id)|削除を実行する|

同じURLでも、HTTPメソッドが違えば別のアクションになる

例えば `/articles` は、GETなら `index`、POSTなら `create`

ルートヘルパーは、URLを文字で直接書かずに、`articles_path` のようなメソッドで書くための名前

URLを変更したときも、ヘルパーを使っていれば書き換えが少なくて済む

`resources` に書く名前は複数形にする

`resources :articles` なら、動くControllerは `ArticlesController`

ルーティングが作るのは「URLとアクションの対応」だけで、アクションそのものやViewのファイルは自分で作る必要がある

必要なルートだけに絞りたいときは、`only` か `except` を使う

|書き方|内容|
|---|---|
|`only: [:index, :show]`|指定したアクションのルートだけ作る|
|`except: [:destroy]`|指定したアクション以外のルートを作る|

## 💻 コード例

ruby

```ruby
# config/routes.rb
Rails.application.routes.draw do
  # 7つのルートをすべて作る
  resources :articles

  # 一覧と詳細だけ作る
  resources :users, only: [:index, :show]

  # 削除以外を作る
  resources :tags, except: [:destroy]

  # 入れ子(ネスト)にする
  resources :articles do
    resources :comments
  end
end
```

特定のIDに対する追加のルートは `member`、全体に対する追加のルートは `collection` で書く

ruby

```ruby
resources :articles do
  member do
    # PATCH /articles/:id/publish → articles#publish
    patch :publish
  end

  collection do
    # GET /articles/search → articles#search
    get :search
  end
end
```

作られたルートの確認

bash

```bash
# ルート(URLとアクションの対応表)を一覧で表示する
bin/rails routes

# articles を含むルートだけに絞って表示する
bin/rails routes -g articles
```

ルートヘルパーの使い方(View)

erb

```erb
<%# 一覧へのリンク %>
<%= link_to "記事一覧", articles_path %>

<%# 詳細へのリンク(ID付き) %>
<%= link_to @article.title, article_path(@article) %>

<%# 削除ボタン(DELETEメソッドで送る) %>
<%= button_to "削除", article_path(@article), method: :delete %>
```

## 🎯 使用場面

- 記事・ユーザー・コメントなど、一覧・詳細・作成・編集・削除ができる機能を作るとき
- Controllerのアクション名を、`index` `show` などの標準的な名前に揃えたいとき
- URLのパターンを、Railsの慣習(RESTful)に沿って統一したいとき

RESTfulは、URLが「何を」、HTTPメソッドが「どうする」を表すという設計の考え方

## ⚠️ 注意点・よくある間違い

- `resources` に書く名前は複数形にする
    - 単数形で書くと、ヘルパー名やControllerの名前が意図と変わってしまう
- `resources :articles` を書いただけでは、ControllerのアクションとViewは作られない
    - ルーティングは、URLとアクションを結びつけるだけ
    - アクションがないと `AbstractController::ActionNotFound`、Viewがないと `ActionController::MissingExactTemplate` のようなエラーになる
- 使わないアクションのルートまで作られてしまう
    - 必要なものだけでよいときは `only:` で絞る
- ルートヘルパーの名前は、アクションごとに決まっている
    - 一覧と作成は `articles_path`(複数形)、詳細・更新・削除は `article_path(@article)`(単数形でIDが必要)
    - 新規作成フォームは `new_article_path`、編集フォームは `edit_article_path(@article)`
- `update` は、PATCHとPUTの両方のルートが作られる
    - ブラウザのフォームはPATCHで送られるのが基本(`form_with` が自動で設定する)
- フォームやリンクから、DELETE・PATCHを送るときは書き方に注意が必要
    - ブラウザのリンクはGETしか送れないので、削除は `button_to` に `method: :delete` を付ける
    - Turboを使う場合は、`link_to` に `data: { turbo_method: :delete }` を付ける方法もある
- 特定のIDに対する追加のルートを `collection` に書いてしまう間違いが多い
    - ID付きなら `member`、ID無しなら `collection`
- `resources` の下にさらに `resources` を重ねすぎると、URLが長くなる
    - ネストは1階層までにするのが望ましい
    - 短くしたいときは `shallow` を使う
- `resource`(単数形)は別のメソッド
    - `resource :profile` のように、1つしか存在しないもの(ログイン中のユーザー自身のプロフィールなど)に使う
    - `index` がなく、URLに `:id` が付かない

## 🔗 関連する知識

- [[routes]]
- [[nested resources]]
- [[shallow]]
- [[namespace]]
- [[root]]
- [[member]]
- [[collection]]
- [[Controller]]
- [[form_with]]
- [[link_to]]
- [[button_to]]
- [[rails routes]]
- [[REST]]

## 💡 自分がつまずいたところ

学習時に確認しておきたいポイント

- `resources :articles` の1行で、どの7つのルートが作られるのか
- 同じURL(`/articles`)でも、GETとPOSTで動くアクションが違う理由
- ルートヘルパーの名前が、アクションごとにどう変わるのか(`articles_path` と `article_path` の違い)
- `new` と `create`、`edit` と `update` が、それぞれ2つに分かれている理由
- `member` と `collection` はどう使い分けるのか
- `resources` と `resource` の違い

## ✅ 理解度チェック

- [ ] 自分の言葉で説明できる
- [ ] コードを読んで理解できる
- [ ] 自分でコードを書ける

## 🔄 復習メモ

### Q1. `resources` は何をするメソッド？

1つのリソースに必要なルーティング(一覧・詳細・新規作成・編集・更新・削除)を、1行でまとめて作るメソッド

### Q2. `resources` はどこに書く？

`config/routes.rb` に書く

View・Controller・Modelのいずれでもなく、ルーティングの設定

### Q3. `resources :articles` で作られる7つのアクションは？

`index` `show` `new` `create` `edit` `update` `destroy`

### Q4. 同じ `/articles` というURLで、`index` と `create` を分けているのは何？

HTTPメソッド

GETなら `index`、POSTなら `create`

### Q5. 一覧と詳細だけのルートを作るには？

`resources :articles, only: [:index, :show]`

### Q6. `resources` と `resource`(単数形)の違いは？

`resources` は、複数あるもの(記事など)に使い、7つのルートが作られる

`resource` は、1つしかないもの(自分のプロフィールなど)に使い、`index` がなく、URLに `:id` が付かない

### Q7. 作られたルートは、どうやって確認する？

`bin/rails routes` で、URLとアクションの対応表を表示して確認する