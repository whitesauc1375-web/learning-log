## 📌 一言でいうと

`resources` の中に別の `resources` を入れて、親子関係をURLで表すルーティングの書き方

「記事の中のコメント」のように、子リソースを親リソースに結びつけたURLが作られる

**分類: ルーティング(`config/routes.rb`)**

View・Controller・Modelの3つのどれでもなく、リクエストを受けてどのControllerのどのアクションに渡すかを決める部分

役割としてはControllerの手前にあたるので、強いて分けるならController側の設定

nestedは「入れ子」という意味

## 📖 仕組み・役割

コメントは、必ずどれかの記事に属している

`resources` を入れ子にすると、「どの記事のコメントか」がURLに含まれる

ruby

```ruby
resources :articles do
  resources :comments
end
```

この書き方で、`comments` のルートはすべて親の記事のIDを含む形で作られる

|アクション|HTTPメソッド|URL|ルートヘルパー|
|---|---|---|---|
|index|GET|/articles/:article_id/comments|article_comments_path(@article)|
|new|GET|/articles/:article_id/comments/new|new_article_comment_path(@article)|
|create|POST|/articles/:article_id/comments|article_comments_path(@article)|
|show|GET|/articles/:article_id/comments/:id|article_comment_path(@article, @comment)|
|edit|GET|/articles/:article_id/comments/:id/edit|edit_article_comment_path(@article, @comment)|
|update|PATCH/PUT|/articles/:article_id/comments/:id|article_comment_path(@article, @comment)|
|destroy|DELETE|/articles/:article_id/comments/:id|article_comment_path(@article, @comment)|

親の `articles` のルート(7つ)も、そのまま作られる

URLの中のIDの名前は、次のように決まる

- 親のID：`:article_id`(親のリソース名の単数形に `_id` が付く)
- 子のID：`:id`

ルートヘルパーは、親から先に引数を渡す

`article_comment_path(@article, @comment)` のように、「親、子」の順に書く

名前も「親の名前 → 子の名前」の順になる(`article_comment_path`)

## 💻 コード例

ruby

```ruby
# config/routes.rb
Rails.application.routes.draw do
  resources :articles do
    resources :comments
  end
end
```

Modelの関連(`has_many` / `belongs_to`)は、別に書く必要がある

ruby

```ruby
class Article < ApplicationRecord
  # dependent: :destroy は、親を削除したときに子もまとめて削除する指定
  has_many :comments, dependent: :destroy
end

class Comment < ApplicationRecord
  belongs_to :article
end
```

Controller(親のIDは `params[:article_id]` で受け取る)

ruby

```ruby
class CommentsController < ApplicationController
  before_action :set_article

  def create
    # 親の記事に紐づけてコメントを作る
    @comment = @article.comments.build(comment_params)

    if @comment.save
      redirect_to @article, notice: "コメントを投稿しました"
    else
      render "articles/show", status: :unprocessable_entity
    end
  end

  def destroy
    # 親の記事のコメントの中から探す
    @comment = @article.comments.find(params[:id])
    @comment.destroy
    redirect_to @article, notice: "コメントを削除しました", status: :see_other
  end

  private

  def set_article
    @article = Article.find(params[:article_id])
  end

  def comment_params
    params.require(:comment).permit(:body)
  end
end
```

View(フォームとリンクには、親と子の両方を渡す)

erb

```erb
<%# 新規作成フォーム: 親の記事と、新しいコメントを渡す %>
<%= form_with model: [@article, Comment.new] do |f| %>
  <%= f.text_area :body %>
  <%= f.submit "投稿する" %>
<% end %>

<%# 削除ボタン: 親と子の両方が必要 %>
<%= button_to "削除", article_comment_path(@article, comment), method: :delete %>
```

作られたルートの確認

bash

```bash
# ルート(URLとアクションの対応表)を、comments を含むものだけに絞って表示する
bin/rails routes -g comments
```

## 🎯 使用場面

- 記事とコメント、ブログと投稿のように、親があって初めて意味を持つ子を扱うとき
- 「この記事のコメント一覧」のように、親ごとに絞った一覧を表示したいとき
- 子を作るときに、どの親に属するかをURLで明確にしたいとき

## ⚠️ 注意点・よくある間違い

- ネストは1階層までにするのが望ましい
    - 何階層も重ねると、URLもヘルパーの引数も長くなって扱いにくい
    - 深くなるときは、`shallow` で親のIDが不要なURLを短くする
- 親のIDを渡し忘れると、`ActionController::UrlGenerationError` になる
    - `article_comments_path` と書くと、`:article_id` が足りないというエラーになる
    - `article_comments_path(@article)` のように、必ず親を渡す
- 親のIDは `params[:article_id]` で、`params[:id]` は子のID
    - 混同しやすいので、どちらが誰のIDか確認する
- 子を探すときは、親から辿る
    - `Comment.find(params[:id])` だと、別の記事のコメントでも見つかってしまう
    - `@article.comments.find(params[:id])` なら、その記事のコメントの中だけから探せる
- ルーティングだけでは、親子の関係は作られない
    - Modelに `has_many` / `belongs_to` を別に書く必要がある
- フォームには、親と子を配列で渡す
    - `form_with model: [@article, @comment]`
    - 親を渡し忘れて `model: @comment` だけにすると、存在しないルートを探してエラーになる
- フォームで親のID(`article_id`)を送らせて受け取る必要はない
    - URLに親のIDが入っているので、Controller側で親から子を作る
- 親のルート(`/articles`)も、そのまま作られる
    - 親のルートも不要なときは、`only:` で絞る

## 🔗 関連する知識

- [[routes]]
- [[resources]]
- [[shallow]]
- [[namespace]]
- [[has_many]]
- [[belongs_to]]
- [[params]]
- [[form_with]]
- [[Controller]]
- [[before_action]]
- [[rails routes]]

## 💡 自分がつまずいたところ

学習時に確認しておきたいポイント

- `resources` を入れ子にすると、URLやヘルパーがどう変わるのか
- `params[:article_id]` と `params[:id]` は、それぞれ誰のIDなのか
- ルートヘルパーに、親と子の両方を渡す理由と順番
- `has_many` / `belongs_to` は、ルーティングとは別に必要なこと
- `form_with` に `[@article, @comment]` と配列で渡す理由
- なぜ、ネストは1階層までがよいとされているのか

## ✅ 理解度チェック

- [ ] 自分の言葉で説明できる
- [ ] コードを読んで理解できる
- [ ] 自分でコードを書ける

## 🔄 復習メモ

### Q1. nested resources は何をする書き方？

`resources` の中に別の `resources` を書いて、親子関係をURLで表す書き方

### Q2. nested resources はどこに書く？

`config/routes.rb` に書く

View・Controller・Modelのいずれでもなく、ルーティングの設定

### Q3. 入れ子にすると、子のURLはどうなる？

親のIDが含まれる

例：`/articles/:article_id/comments/:id`

### Q4. 入れ子のURLで、`params[:article_id]` と `params[:id]` はそれぞれ何？

`params[:article_id]` は親(記事)のID

`params[:id]` は子(コメント)のID

### Q5. 入れ子のルートヘルパーに、引数が必要なのはなぜ？

URLに親のIDが含まれているので、どの親かを渡す必要があるため

`article_comments_path(@article)` のように、親から順に渡す

### Q6. ネストは何階層までにするのが望ましい？

1階層まで

深くなるときは、`shallow` を使って短くする

### Q7. 子を探すとき、`Comment.find` ではなく `@article.comments.find` を使うのはなぜ？

その記事に属するコメントの中だけから探すため

`Comment.find` だと、別の記事のコメントでも見つかってしまう