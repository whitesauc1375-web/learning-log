
## 📌 一言でいうと

Controllerの中で例外(エラー)が発生したときに、どう処理するかをまとめて決めておくメソッド

アクションごとにエラー処理を書かなくても、1か所に書いておけば全アクションに効く

**分類: Controller(クラスの中に書く宣言)**

View・Modelではなく、リクエスト処理中のエラーへの対応を決めるControllerの役割

アクションの中ではなく、クラスの直下（`def` の外）に書く

## 📖 仕組み・役割

例外は、エラーが起きたことを知らせるRubyの仕組み

例外が発生すると、何も対処しなければ処理が止まって、エラー画面（本番では500エラー）になる

`rescue_from` は「この種類の例外が起きたら、このメソッドで処理する」という対応表を作る

ruby

```ruby
rescue_from 例外のクラス, with: :処理するメソッド名
```

流れは次の通り

1. Controllerのアクション（または `before_action`）の中で例外が発生する
2. Railsが、`rescue_from` で登録された例外の中に一致するものがあるか探す
3. 一致すれば、`with:` で指定したメソッドが実行される
4. 一致しなければ、通常通りエラーになる

`begin ~ rescue` との違いは次の通り

||begin ~ rescue|rescue_from|
|---|---|---|
|書く場所|処理の中|Controllerのクラスの直下|
|効く範囲|囲んだ部分だけ|そのControllerの全アクション|
|継承|されない|子のControllerにも効く|

`ApplicationController` に書くと、すべてのControllerに効く

特定のControllerに書けば、そのControllerだけに効く

よく使う例外は次の通り

|例外|起きる場面|返すステータス|
|---|---|---|
|`ActiveRecord::RecordNotFound`|`find` で対象が見つからない|404（`:not_found`）|
|`Pundit::NotAuthorizedError`|`authorize` で権限がないと判定された|403（`:forbidden`）またはリダイレクト|
|`ActiveRecord::RecordInvalid`|`save!` `create!` でバリデーションに失敗した|422（`:unprocessable_entity`）|
|`ActionController::ParameterMissing`|`params.require` のキーがない|400（`:bad_request`）|

渡し方は2通りある

|書き方|内容|
|---|---|
|`rescue_from ○○, with: :メソッド名`|別に定義したメソッドで処理する|
|`rescue_from ○○ do \|e\| ... end`|ブロック（`do ~ end`）の中で処理する|

処理するメソッドは、例外のオブジェクトを引数で受け取れる

ruby

```ruby
def record_not_found(exception)
  # exception.message でエラーの内容がわかる
end
```

引数は不要なら省略できる

## 💻 コード例

ruby

```ruby
class ApplicationController < ActionController::Base
  # 見つからないとき
  rescue_from ActiveRecord::RecordNotFound, with: :record_not_found

  # 権限がないとき（Punditのauthorizeで発生する例外）
  rescue_from Pundit::NotAuthorizedError, with: :user_not_authorized

  private

  def record_not_found
    render file: Rails.public_path.join("404.html"), status: :not_found, layout: false
  end

  def user_not_authorized
    redirect_to root_path, alert: "権限がありません"
  end
end
```

ruby

```ruby
class ArticlesController < ApplicationController
  def show
    # 見つからなければ RecordNotFound が発生して、record_not_found が動く
    @article = Article.find(params[:id])
  end
end
```

JSONを返すAPIの場合

ruby

```ruby
class Api::BaseController < ActionController::API
  rescue_from ActiveRecord::RecordNotFound do |e|
    render json: { error: e.message }, status: :not_found
  end
end
```

## 🎯 使用場面

- 存在しないIDにアクセスされたときに、404ページを返したいとき
- Punditの `authorize` で権限がなかったときに、トップページへ戻したいとき
- APIで、エラーの形式（JSON）を全アクションで統一したいとき
- アクションごとに同じエラー処理を書くのを避けたいとき

## ⚠️ 注意点・よくある間違い

- `rescue_from` はアクションの中ではなく、クラスの直下に書く
    - `def` の中に書くと動かない
- 処理するメソッドでは、`render` か `redirect_to` で必ず応答を返す
    - 何も返さないと、ユーザーには意図しない画面になる
- 同じ例外に複数の `rescue_from` を書いたときは、あとに書いたものが優先される
    - Railsは、下から上の順に一致するものを探すため
    - 広い範囲の例外（`StandardError` など）は先に書き、細かい例外をあとに書く
- `rescue_from StandardError` や `rescue_from Exception` のような広い例外の指定は避ける
    - プログラムのミス（`NoMethodError` など）まで握りつぶして、原因がわからなくなる
    - 使う場合は、ログに出す処理を必ず入れる
- 処理するメソッドの中で新たに起きた例外は、同じ `rescue_from` では処理されない
- `RecordNotFound` は、`rescue_from` を書かなくても本番環境では404になる
    - 開発環境ではエラーの詳細画面が出るので、404ページを確認したいときは `rescue_from` で自分で処理するか、本番に近い設定で確認する
- 処理するメソッドは `private` に書くのが一般的
    - `with:` で指定するのはメソッド名のシンボルなので、`private` でも呼ばれる
- Controller以外（ActiveJobなど）でも使える仕組みだが、書き方の基本は同じ

## 🔗 関連する知識

- [[Controller]]
- [[ApplicationController]]
- [[authorize]]
- [[Pundit]]
- [[ActiveRecord::RecordNotFound]]
- [[before_action]]
- [[render]]
- [[redirect_to]]
- [[HTTPステータスコード]]
- [[例外処理]]

## 💡 自分がつまずいたところ

学習時に確認しておきたいポイント

- 例外とは何か、`begin ~ rescue` とはどう違うのか
- `rescue_from` をどこに書くのか（アクションの中ではないこと）
- `ApplicationController` に書くと、どこまで効くのか
- `with:` に渡すのはメソッド名のシンボルで、実行ではないこと
- 同じ例外に複数書いたとき、どちらが優先されるのか
- なぜ `rescue_from StandardError` が危険なのか

## ✅ 理解度チェック

- [ ] 自分の言葉で説明できる
- [ ] コードを読んで理解できる
- [ ] 自分でコードを書ける

## 🔄 復習メモ

### Q1. `rescue_from` は何をするメソッド？

Controllerの中で例外が発生したときに、どのメソッドで処理するかをまとめて決めておくメソッド

### Q2. `rescue_from` はどこに書く？

Controllerのクラスの直下に書く（アクションの `def` の中には書かない）

全Controllerに効かせたいときは `ApplicationController` に書く

### Q3. `rescue_from ActiveRecord::RecordNotFound, with: :record_not_found` は何をしている？

`find` などで対象が見つからずに `RecordNotFound` が発生したとき、`record_not_found` メソッドを実行するように登録している

### Q4. `begin ~ rescue` と `rescue_from` の違いは？

`begin ~ rescue` は囲んだ部分だけに効く

`rescue_from` は、そのController全体（子のControllerも含む）に効く

### Q5. 同じ例外に複数の `rescue_from` を書くと、どちらが使われる？

あとに書いたもの

### Q6. `rescue_from StandardError` を書くと何が困る？

プログラムのミスによるエラーまで処理してしまい、原因に気づけなくなる