# Swiftとは
iOSアプリなどApple製品で使えるアプリケーションを開発できます。
またSwiftだけで開発ができるのも魅力です。

# 前提
プログラミングの基礎はわかっている前提で、変数の説明などは省きます。

# 参考動画

https://www.youtube.com/watch?v=x8izf43bjHk

# 環境構築
まず```Xcodeを導入```します。Xcodeをインストールまでしてみましょう。

https://developer.apple.com/jp/xcode/

あとXcodeはターミナルがないみたいなので、Macに入っているターミナルを使う必要があります。


# GitHubとXcodeを連携
これを参考にしながらGitHubと連携させました。

https://qiita.com/hcrane/items/7a422bdf76091befc8c4

# 変数の中身確認
ここから実装していきます。

```MyPlayground.playground/Contents.swift
//コメント

//変数
var name = "noriaki"
var number = 100

//変数の中身確認
print(name)
```
- Xcodeの結果
こんな感じで出力されます。

<img width="939" alt="スクリーンショット 2024-06-16 17 46 49" src="https://github.com/Hashimoto-Noriaki/swift-training/assets/73786052/8340bdb6-211b-4ffa-b5f9-c6aac8c36e03">

- 変数の上書き
以下のようにすると上書きされます。

```MyPlayground.playground/Contents.swift
//コメント

//変数
var name = "noriaki"
var number = 100

//変数の中身確認
name = "太郎"
print(name)
```

# 定数
定数の書き方です。
```MyPlayground.playground/Contents.swift
//定数
//上書き不可
let age = 28
let tax = 1.1
let year = 2024

//出力結果
//28
//1.1
//2024
```

# データ型
データ型の定義方法です。
```MyPlayground.playground/Contents.swift
//String型(文字列)
var str:String = "これは文字列"

//Int型(整数)
var int: Int = 1

//Float型/Double型 少数  扱えるデータ量の違い
var float: Float = 1.23456789
var double: Double = 1.23456789

```

![スクリーンショット 2024-06-16 18.26.51.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/1748789/b1f7b12c-1fa9-daea-ddd9-9b603de6e3ca.png)

# 演算

```MyPlayground.playground/Contents.swift
//演算
//+ - * / %
print(10 + 5)
print(10 - 6)
print(5 * 8)
print(10 / 2)
print(20 % 3)
print(5 + 5)
print("1" + "2" + "です")

//15
//4
//40
//5
//2
//10
//12です
```
# 条件分岐(if文)
80以上なら合格で、80以下なら不合格。

```MyPlayground.playground/Contents.swift
//条件分岐(if)
//Swiftでは、変数、関数をつけるときはキャメルケース
var myScore: Int = 85

if 80 <= myScore {
    print("合格")
}else {
    print("不合格")
}
//合格
```
誕生日の時に「おめでとう」の通知が飛ぶシステムを例に出してみます。
```MyPlayground.playground/Contents.swift
//Xの誕生日の時に「おめでとう」の通知が飛ぶシステム
var today: Int = 15
let birthday: Int = 0219

if today == birthday {
    print("誕生日おめでとう")
} else {
    print("今日は\(today)なので、あなたの誕生日ではない")
}

//\(today)は変数の組み込み

//今日は15なので、あなたの誕生日ではない
```

# 関数
まずは基本的な形です。
```MyPlayground.playground/Contents.swift
//関数
//処理をまとめることができるもの
func callMyPetName(){
    print("ポチ")
    print("ちび")
}

//呼び出し
callMyPetName()

//ポチ
//ちび
```
次は引数を例に出していきます。
```MyPlayground.playground/Contents.swift
//引数
//引数でデータを変更できる
func callMyPetName(_ name: String){
    print("\(name)!")
}

callMyPetName("ポチ")
callMyPetName("たま")

//ポチ!
//たま!
```

次は返り値です。
```MyPlayground.playground/Contents.swift
//戻り値　返り値
func callMyName(name: String) -> String {
    return name + "!"
}

print(callMyName(name:"太郎"))

//太郎
```

# 配列
```MyPlayground.playground/Contents.swift
//配列
var animal = ["犬","猫","猿","リス"]
print(animal[2])
//猿
```

# 繰り返し処理
```MyPlayground.playground/Contents.swift
//for文(ループ、繰り返し処理)
//print(1)
//print(2)
//print(3)
//print(4)
//print(5)
//print(6)
//print(7)
//print(8)
//print(9)
//print(10)

for i in 1...10{
    print(i)
}


//1
//2
//3
//4
//5
//6
//7
//8
//9
//10
```

# クラスとインスタンス
クラスとインスタンスを作ってみます。
```MyPlayground.playground/Contents.swift
// クラスとインスタンス
// クラスが設計書　この設計書をベースに複製
// Instagramを例にする
// このクラスが設計書
class Instagram {
    var userId: String!
    var date: Int!
    var content: String!
    var image: String!  // 画像のURLなど

    func post() {
        print("UserID: \(userId!)")
        print("日付: \(date!)")
        print("投稿内容: \(content!)")
        print("画像: \(image!)")
    }
}

// 複製
let postData1 = Instagram()
postData1.userId = "@My_Instagram_ID"
postData1.date = 15
postData1.content = "新しいカフェに行ったよ"
postData1.image = "cafe_image_url"
postData1.post()

let postData2 = Instagram()
postData2.userId = "@nature_lover"
postData2.date = 200
postData2.content = "ハイキングの写真"
postData2.image = "hiking_image_url"
postData2.post()


//UserID: @My_Instagram_ID
//日付: 15
//投稿内容: 新しいカフェに行ったよ
//画像: cafe_image_url
//UserID: @nature_lover
//日付: 200
//投稿内容: ハイキングの写真
//画像: hiking_image_url
```

# 学習ツール

<h3>Swift playground</h3>
swiftがゲーム感覚で学べます。

https://www.apple.com/jp/swift/playgrounds/

