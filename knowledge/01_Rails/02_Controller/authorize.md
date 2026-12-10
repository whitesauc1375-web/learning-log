## 📌 一言でいうと

「今のユーザーに、この操作をする権限があるか」を確認するメソッド

権限がなければ例外を発生させて、処理をそこで止める

**分類: Controller(アクションの中で呼ぶメソッド)**

Railsに最初から入っているメソッドではなく、Pundit（パンディット）というgemのメソッド

gemは、Rubyに機能を追加するための部品のこと

呼び出すのはControllerだが、権限のルール本体は `app/policies` のPolicyクラスに書く

PolicyクラスはView・Controller・Modelのどれでもなく、Punditが追加する権限判定専用の層

## 📖 仕組み・役割

`authorize @article` が呼ばれると、次の流れで権限が判定される

1. Controllerのアクションの中で `authorize @article` が呼ばれる
2. Punditが、渡されたオブジェクトのクラス名からPolicyクラスを探す（`Article` なら `ArticlePolicy`）
3. 今のアクション名に `?` を付けたメソッドを呼ぶ（`update` アクションなら `update?`）
4. `true` が返れば、そのまま処理が続く
5. `false` が返れば、`Pundit::NotAuthorizedError` という例外が発生して、処理が止まる

Policyクラスの中では、次の2つが使える

- `user`：今ログインしているユーザー（`current_user`）
- `record`：`authorize` に渡したオブジェクト（上の例なら `@article`）

「認証」と「認可」は、確認する内容が違う

||認証（authentication）|認可（authorization）|
|---|---|---|
|確認すること|誰なのか|何をしてよいのか|
|例|ログインしているか|自分の記事だけ編集できるか|
|主な書き方|`require_login` など|`authorize @article`|

`authorize` は認可を担当する

ログインしていること（認証）が済んでいる前提で、ユーザーごとの権限を判定する

引数の渡し方によって、判定の方法を変えられる

|書き方|意味|
|---|---|
|`authorize @article`|アクション名に対応するメソッド（`update?` など）で判定|
|`authorize @article, :edit?`|呼ぶメソッド名を自分で指定して判定|

## 💻 コード例

Punditを使い始めるときの準備

bash

```bash
# Gemfileにpunditを追加して、インストールまで実行する
bundle add pundit

# 共通の土台になる app/policies/application_policy.rb を作る
rails g pundit:install

# Article用のポリシー app/policies/article_policy.rb を作る
rails g pundit:policy Article
```

Policyクラス（権限のルールを書く）

ruby

```ruby
# app/policies/article_policy.rb
class ArticlePolicy < ApplicationPolicy
  # 自分が書いた記事だけ更新できる
  def update?
    record.user_id == user.id
  end

  # 削除も、更新と同じルールにする
  def destroy?
    update?
  end
end
```

Controller（`authorize` を呼ぶ）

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

class ArticlesController < ApplicationController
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
- ユーザーの種類（一般・管理者など）によって、できる操作を分けたいとき
- Viewで、権限がある人にだけボタンやリンクを表示したいとき

## ⚠️ 注意点・よくある間違い

- `authorize` はRails標準のメソッドではない
    - Punditのgemを入れていないと `NoMethodError` になる
- Controllerに `include Pundit::Authorization` を書く必要がある
    - 古いバージョンのPunditでは `include Pundit` と書く
- Viewでリンクを隠すだけでは不十分
    - URLを直接入力されると、画面に出ていなくてもアクセスできてしまう
    - Controllerでも必ず `authorize` を呼ぶ
- `authorize` の呼び忘れは、エラーにならない
    - 権限チェックをしていないアクションは、誰でも実行できてしまう
    - `after_action :verify_authorized` を書くと、呼び忘れを例外で検出できる
- Policyのメソッド名は、アクション名に `?` を付けた形になる
    - `edit` アクションでは `edit?`、`new` アクションでは `new?` が呼ばれる
    - `application_policy.rb` では、`edit?` が `update?` を、`new?` が `create?` を呼ぶ作りになっている
- `NotAuthorizedError` を `rescue_from` で処理しないと、エラー画面になる
    - 権限がないときの移動先やメッセージは、自分で決める
- 判定に使う `user` は、デフォルトでは `current_user` が使われる
    - ログイン機能で `current_user` が使える状態になっている必要がある
- 似た名前で、CanCanCanというgemの `authorize!` もある
    - Punditとは別のgemで、書き方も違う

## 🔗 関連する知識

- [[Controller]]
- [[Pundit]]
- [[policy]]
- [[authenticate]]
- [[require_login]]
- [[before_action]]
- [[current_user]]
- [[redirect_to]]
- [[rescue_from]]

## 💡 自分がつまずいたところ

学習時に確認しておきたいポイント

- 認証（authenticate）と認可（authorize）は、それぞれ何を確認するのか
- `authorize` を呼ぶと、どのPolicyクラスのどのメソッドが動くのか
- Policyの中の `user` と `record` は、それぞれ何が入っているのか
- 権限がなかったとき、どこで・どうやって処理を止めているのか
- Viewで `policy(@article).update?` を使うだけでは足りない理由

## ✅ 理解度チェック

- [ ] 自分の言葉で説明できる
- [ ] コードを読んで理解できる
- [ ] 自分でコードを書ける

## 🔄 復習メモ

### Q1. `authorize` は何をするメソッド？

今のユーザーに、その操作をする権限があるかを確認するメソッド

権限がなければ `Pundit::NotAuthorizedError` が発生する

### Q2. `authorize` はどこで使う？

Controllerのアクションの中で呼ぶ

権限の判定ルール自体は、`app/policies` のPolicyクラスに書く

### Q3. `authorize @article` を `update` アクションで呼ぶと、何が実行される？

`ArticlePolicy` の `update?` メソッドが実行される

`true` なら続行、`false` なら例外が発生する

### Q4. Policyクラスの中で使える `user` と `record` は何？

`user` は今ログインしているユーザー

`record` は `authorize` に渡したオブジェクト（例：`@article`）

### Q5. 認証と認可の違いは？

認証は「誰なのか」を確認すること（例：ログインしているか）

認可は「何をしてよいのか」を確認すること（例：自分の記事だけ編集できるか）

### Q6. Viewで編集リンクを隠せば、Controllerの `authorize` は不要？

不要ではない

URLを直接入力すればアクセスできてしまうため、Controllerでも `authorize` で止める必要がある
