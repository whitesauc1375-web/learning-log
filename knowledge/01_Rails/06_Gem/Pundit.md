## 📌 一言でいうと

「誰が・何を・してよいか」という権限(認可)の管理を、Railsでシンプルに書けるようにするgem

読み方は「パンディット」

gemは、Rubyに機能を追加するための部品のこと

**分類: gem(ライブラリ)**

View・Controller・Modelのどれでもなく、権限判定用のPolicy(ポリシー)クラスという新しい層を追加する

使うときは、Controllerから `authorize` を呼び、ルール本体は `app/policies` のPolicyクラスに書く

## 📖 仕組み・役割

Punditは「モデルごとにPolicyクラスを1つ作って、そこに権限のルールを書く」という考え方

Policyクラスは、特別な仕組みを持たない普通のRubyのクラス

名前は、Railsの命名規則に沿って決める

|モデル|Policyクラス|ファイル|
|---|---|---|
|`Article`|`ArticlePolicy`|`app/policies/article_policy.rb`|
|`Comment`|`CommentPolicy`|`app/policies/comment_policy.rb`|

Policyクラスの中では、次の2つが使える

- `user`：今ログインしているユーザー（デフォルトでは `current_user`）
- `record`：判定の対象になるオブジェクト（例：`@article`）

ルールは、アクション名に `?` を付けたメソッドで書く（`update?` `destroy?` など）

`true` なら許可、`false` なら禁止という意味

Punditが提供する主な機能は次の通り

|名前|使う場所|役割|
|---|---|---|
|Policyクラス|`app/policies`|権限のルールを書く|
|`authorize`|Controller|1件の操作に権限があるかを確認する（なければ例外）|
|`policy(record)`|Controller・View|Policyのメソッドを呼んで、`true` / `false` を得る|
|`policy_scope` と `Scope`|Controller|権限のあるレコードだけに絞り込む|
|`verify_authorized`|Controller|`authorize` の呼び忘れを検出する|

PunditはログインのPunditではなく、ログイン機能（認証）は別のものが必要

ログイン機能には、SorceryやDeviseなどを使う

`current_user` が使える状態になっていて、はじめてPunditが機能する

同じ認可用のgemに、CanCanCanもある

||Pundit|CanCanCan|
|---|---|---|
|ルールを書く場所|モデルごとのPolicyクラス|Abilityクラス1か所|
|Controllerでの確認|`authorize @article`|`authorize! :update, @article`|
|Viewでの確認|`policy(@article).update?`|`can? :update, @article`|

## 💻 コード例

導入の手順

bash

```bash
# Gemfileにpunditを追加して、インストールまで実行する
bundle add pundit

# 共通の土台になる app/policies/application_policy.rb を作る
rails g pundit:install

# Article用のポリシー app/policies/article_policy.rb を作る
rails g pundit:policy Article
```

Controllerの準備（全Controllerで使えるようにする）

ruby

```ruby
class ApplicationController < ActionController::Base
  include Pundit::Authorization

  # 権限がなかったときの処理
  rescue_from Pundit::NotAuthorizedError, with: :user_not_authorized

  private

  def user_not_authorized
    redirect_to root_path, alert: "権限がありません"
  end
end
```

Policyクラス（権限のルールを書く）

ruby

```ruby
# app/policies/article_policy.rb
class ArticlePolicy < ApplicationPolicy
  # 管理者か、自分が書いた記事なら更新できる
  def update?
    user.admin? || record.user_id == user.id
  end

  def destroy?
    update?
  end

  # 一覧に表示してよいレコードを絞り込む
  class Scope < ApplicationPolicy::Scope
    def resolve
      user.admin? ? scope.all : scope.where(user_id: user.id)
    end
  end
end
```

Controller（`authorize` と `policy_scope` を使う）

ruby

```ruby
class ArticlesController < ApplicationController
  def index
    # 権限のある記事だけを取得する
    @articles = policy_scope(Article)
  end

  def update
    @article = Article.find(params[:id])
    authorize @article # ArticlePolicy の update? が呼ばれる

    if @article.update(article_params)
      redirect_to @article
    else
      render :edit, status: :unprocessable_entity
    end
  end
end
```

View（権限がある人にだけリンクを表示する）

erb

```erb
<% if policy(@article).update? %>
  <%= link_to "編集", edit_article_path(@article) %>
<% end %>
```

## 🎯 使用場面

- 自分が投稿した記事だけ、編集・削除できるようにするとき
- 管理者だけが使える画面や操作を作るとき
- ユーザーごとに、一覧に表示するデータを変えたいとき（`policy_scope`）
- Viewで、権限がある人にだけボタンやリンクを表示したいとき

## ⚠️ 注意点・よくある間違い

- Punditは認可の仕組みで、ログイン機能（認証）は含まれていない
    - ログイン機能は別に用意して、`current_user` が使える状態にしておく
- Controllerに `include Pundit::Authorization` を書く必要がある
    - 古いバージョンのPunditでは `include Pundit` と書く
- `authorize` の呼び忘れは、エラーにならない
    - 権限チェックをしていないアクションは、誰でも実行できてしまう
    - `after_action :verify_authorized` を書くと、呼び忘れを例外で検出できる
- Policyクラスの名前や置き場所が規則とずれていると、`Pundit::NotDefinedError` になる
    - `Article` なら `ArticlePolicy`、置き場所は `app/policies`
- Viewでリンクを隠すだけでは不十分
    - URLを直接入力されると、画面に出ていなくてもアクセスできてしまう
    - Controllerでも必ず `authorize` を呼ぶ
- `Scope` の `resolve` メソッドを書かずに `policy_scope` を使うと、エラーになる
- `user.admin?` のようなメソッドは、Punditが用意しているものではない
    - 管理者かどうかを判定する仕組みは、Userモデル側で自分で作る
- 権限がなかったときの `NotAuthorizedError` は、`rescue_from` で処理しないとエラー画面になる

## 🔗 関連する知識

- [[authorize]]
- [[policy]]
- [[Controller]]
- [[authenticate]]
- [[require_login]]
- [[current_user]]
- [[before_action]]
- [[rescue_from]]
- [[gem]]
- [[Gemfile]]

## 💡 自分がつまずいたところ

学習時に確認しておきたいポイント

- 認証（authenticate）と認可（authorize）の違い
- Punditは何を解決してくれるgemなのか
- Policyクラスを、どのモデルに対して・どこに作るのか
- `authorize`、`policy`、`policy_scope` はそれぞれいつ使うのか
- Punditだけで、ログイン機能まで作れるのか

## ✅ 理解度チェック

- [ ] 自分の言葉で説明できる
- [ ] コードを読んで理解できる
- [ ] 自分でコードを書ける

## 🔄 復習メモ

### Q1. Punditは何をするgem？

「誰が・何を・してよいか」という権限(認可)の管理を、Policyクラスにまとめて書けるようにするgem

### Q2. Punditはログイン機能を提供する？

提供しない

ログイン機能（認証）は、SorceryやDeviseなどで別に用意する

### Q3. Policyクラスはどこに、どんな名前で作る？

`app/policies` に、モデル名に `Policy` を付けた名前で作る

例：`Article` なら `app/policies/article_policy.rb`（クラス名は `ArticlePolicy`）

### Q4. Policyの中で使える `user` と `record` は何？

`user` は今ログインしているユーザー（`current_user`）

`record` は判定の対象になるオブジェクト（例：`@article`）

### Q5. `authorize` と `policy_scope` はどう使い分ける？

`authorize` は、1件の操作に権限があるかを確認するときに使う（なければ例外）

`policy_scope` は、一覧などで、権限のあるレコードだけに絞り込むときに使う

### Q6. `authorize` を書き忘れるとどうなる？

エラーにならず、誰でもその操作ができてしまう

`after_action :verify_authorized` を書いておけば、呼び忘れを検出できる