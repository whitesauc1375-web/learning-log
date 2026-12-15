
# numericality

## 📌 一言でいうと

入力された値が「数値であること」を確認するバリデーションのオプション

数値であることに加えて、整数だけ・0以上だけ・範囲内だけ、といった条件も付けられる

**分類: Model(`validates` に渡すオプション)**

Modelのクラスの中で、`validates` と組み合わせて書く

View・Controllerではなく、保存するデータのルールを決めるModelの役割

## 📖 仕組み・役割

フォームから送られてきた値は、数字に見えても最初は文字列として届く

`numericality` は、その値が数値として扱えるかを、保存の前に確認する

ruby

```ruby
validates :price, numericality: true
```

確認の流れは次の通り

1. `save` や `create` などで保存しようとすると、バリデーションが実行される
2. `numericality` が、値が数値かどうかを調べる
3. 数値なら、そのまま次の処理に進む
4. 数値でなければ、エラーが `errors` に追加されて、保存されない

条件を足すときは、`numericality` にハッシュで渡す

ruby

```ruby
validates :price, numericality: { only_integer: true, greater_than_or_equal_to: 0 }
```

主なオプションは次の通り

|オプション|意味|
|---|---|
|`only_integer: true`|整数だけを許可する(`1.5` はエラー)|
|`greater_than: n`|`n` より大きい|
|`greater_than_or_equal_to: n`|`n` 以上|
|`less_than: n`|`n` より小さい|
|`less_than_or_equal_to: n`|`n` 以下|
|`equal_to: n`|`n` と等しい|
|`other_than: n`|`n` 以外|
|`in: 範囲`|範囲の中の値(例：`in: 1..100`、Rails 7.0から)|
|`odd: true` / `even: true`|奇数だけ / 偶数だけ|
|`allow_nil: true`|`nil` のときは、チェックしない|

エラーメッセージは、条件ごとに決まっている

|原因|エラーの種類|
|---|---|
|数値ではない|`not_a_number`|
|整数ではない|`not_an_integer`|
|大きさの条件を満たさない|`greater_than` `less_than` など|

## 💻 コード例

ruby

```ruby
class Product < ApplicationRecord
  # 数値であること
  validates :weight, numericality: true

  # 0以上の整数であること
  validates :price, numericality: { only_integer: true, greater_than_or_equal_to: 0 }

  # 1から100までの整数であること
  validates :quantity, numericality: { only_integer: true, in: 1..100 }

  # 未入力(nil)は許可して、入力されたときだけ数値かどうかを調べる
  validates :discount, numericality: { greater_than_or_equal_to: 0 }, allow_nil: true
end
```

動きの確認(コンソールなど)

ruby

```ruby
product = Product.new(price: "abc")
product.valid?                  # => false
product.errors[:price]          # => ["is not a number"]

product = Product.new(price: -1)
product.valid?                  # => false（0以上ではない）
```

`presence` などと並べて書くこともできる

ruby

```ruby
validates :price, presence: true, numericality: { only_integer: true }
```

## 🎯 使用場面

- 価格・数量・年齢など、数値として扱う入力を確認するとき
- 「0以上」「1〜100の間」のように、数値の範囲を制限したいとき
- 整数だけを受け付けたいとき(個数など)
- 数値でない文字が入力されたときに、エラーメッセージを表示したいとき

## ⚠️ 注意点・よくある間違い

- `nil` や空の入力は、そのままだとエラーになる
    - `numericality` は「数値であること」を確認するので、未入力は数値ではないと判断される
    - 任意の項目にしたいときは `allow_nil: true` を付ける
- 判定されるのは、型変換する前の入力値
    - DBの列が `integer` でも、`"abc"` と入力されたことが検出できる
    - 型変換後の値だけを見ているわけではない
- バリデーションはRailsの中だけの確認
    - `update_column` や `insert_all` のようにバリデーションを通らない書き方では、確認されない
    - DBの制約(`null: false` など)は、マイグレーションで別に設定する
- `f.number_field` は、ブラウザ側で数値の入力を促すだけ
    - 送信内容は書き換えられるので、Modelの `numericality` は省略できない
- `validates :price, numericality: true` を書いても、整数かどうかは確認されない
    - 小数も許可されるので、整数だけにしたいときは `only_integer: true` を付ける
- オプションは `numericality: { ... }` の中に書く
    - `validates :price, numericality: true, greater_than: 0` のように外に書くと、意図した動きにならない
- エラーメッセージは、デフォルトでは英語
    - 日本語で出したいときは、ロケールファイルで設定する

## 🔗 関連する知識

- [[validates]]
- [[validation]]
- [[presence]]
- [[length]]
- [[uniqueness]]
- [[inclusion]]
- [[errors]]
- [[number_field]]
- [[allow_nil]]

## 💡 自分がつまずいたところ

学習時に確認しておきたいポイント

- `numericality` は、どこに・どう書くのか
- フォームの入力は文字列なのに、数値かどうかをどう調べているのか
- `only_integer` を付けないと、何が許可されるのか
- 未入力(`nil`)のとき、どうなるのか
- `presence` と `numericality` の違いと、組み合わせ方
- `number_field` があるのに、Modelのバリデーションが必要な理由

## ✅ 理解度チェック

- [ ] 自分の言葉で説明できる
- [ ] コードを読んで理解できる
- [ ] 自分でコードを書ける

## 🔄 復習メモ

### Q1. `numericality` は何をするオプション？

入力された値が数値であることを確認する(条件を付けて、整数だけや範囲内だけに制限もできる)

### Q2. `numericality` はどこに書く？

Modelの中で、`validates` に渡すオプションとして書く

### Q3. `numericality: true` と `numericality: { only_integer: true }` の違いは？

`true` は、小数も含めて数値であればよい

`only_integer: true` は、整数だけを許可する(`1.5` はエラー)

### Q4. 0以上の整数だけを許可するには？

`validates :price, numericality: { only_integer: true, greater_than_or_equal_to: 0 }`

### Q5. 未入力(`nil`)を許可するには？

`allow_nil: true` を付ける

付けないと、`nil` は数値ではないとしてエラーになる

### Q6. `number_field` があるのに、`numericality` が必要なのはなぜ？

`number_field` はブラウザ側の入力補助にすぎず、送信内容は書き換えられるため

サーバー側(Model)でも必ず確認する必要がある