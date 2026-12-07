ScratchVM on Scratch Code - SVMSC 仕様書 (改訂版)

==================================================
0. 基本ルール
==================================================

0-1. 文字
  - 記号・空白・コマンドはすべて半角で書く (全角は文字列の中だけ)。

0-2. コメント
  - // から行末まではコメント。

0-3. 型
  数     : 10  -3  0.5
  文字   : "hello"  "こんにちは"   (ダブルクオーテーションで囲む。" は \" と書く)
  真偽   : <...> の形のもの
  名前   : "Sprite1" のように文字として書く (スプライト名・コスチューム名・音名・変数名・メッセージ名)
  色     : "#ff0000" のように文字として書く
  キー名 : "a"  "space"  "up"  "down"  "left"  "right"  "enter"  など

0-4. 括弧の役割 (すべて役割が違うので混ぜない)
  ( )  値ブロック (数・文字を返す丸いやつ)   例: (x)  ((x) + 1)
  < >  条件ブロック (真偽を返す)             例: <touch edge>
  { }  命令のまとまり                        例: repeat 10 { move 10 }
  [ ]  計算の順序をまとめる (演算の中だけ)   例: ([2 + 3] * 4)

0-5. 引数に入れられるもの
  - 「値」と書いてある所には、数のリテラル、または ( ) の値ブロックを入れられる。
  - 「文字」と書いてある所には、"..." のリテラル、または ( ) の値ブロックを入れられる。
  - 「条件」と書いてある所には、< > の条件ブロックを入れる。

0-6. 文
  - 1行に命令を1つ書く。
  - { は命令と同じ行の末尾に書き、} は単独の行に書く。
  - インデントは自由 (意味を持たない)。
  - else は } と同じ行に書く:   } else {

0-7. 略号を使わない
  - 命令の引数は省略せず単語で書く (send, glide, create など)。

==================================================
1. プログラムの構造
==================================================

プログラムは when ブロックと function define (自作ブロック) の集まりで、
命令はそれらの { } の中でしか書けない。
プログラムの開始点になれるのは when だけ。function define は呼ばれたときだけ動く。

  when flag {
    命令
  }

  function define 関数名 引数名 {
    命令
  }

==================================================
2. イベント (when / message)
==================================================

## when
when flag { ... }                         // 緑の旗が押されたとき
when key "キー名" { ... }                 // キーが押されたとき
when thisspriteclick { ... }              // このスプライトが押されたとき
when message "メッセージ名" { ... }       // メッセージを受け取ったとき
when clonestart { ... }                   // クローンされたとき

## message
message send "メッセージ名"               // 送る
message sendwait "メッセージ名"           // 送って、処理が終わるまで待つ

==================================================
3. 動き
==================================================

## move
move 値                                   // 値歩動かす

## go
go random                                 // ランダムな位置へ
go sprite "スプライト名"                  // そのスプライトの位置へ
go sprite mouse                           // マウスポインターへ (mouse は引用符なし)
go set xy 値 値
go set x 値
go set y 値
go change x 値
go change y 値

## go glide (指定した秒数で動く)
go glide 秒 random
go glide 秒 sprite "スプライト名"
go glide 秒 sprite mouse
go glide 秒 xy 値 値

## direction
direction right 値                        // 右に回す
direction left 値                         // 左に回す
direction set 値                          // 向きを決める
direction sprite "スプライト名"           // そのスプライトの方を向く
direction sprite mouse                    // マウスポインターの方を向く
direction rotation all/leftright/none     // 回転方法 (どれか1つを書く)

## 値ブロック
(x)
(y)
(direction)

==================================================
4. 見た目
==================================================

## say
say "文字"
think "文字"
say "文字" for 秒
think "文字" for 秒

## costume
costume set "コスチューム名"              // 名前で指定
costume set 番号                          // 数 (または値ブロック) なら番号で指定
costume next

## size
size set 値
size change 値

## effect
effect 効果名 set 値
effect 効果名 change 値
effect clear
  効果名 : color / fisheye / whirl / pixelate / mosaic / brightness / ghost
          (引用符なしで書く)

## view
view show
view hide

## layer
layer set front/back                      // 最前面 / 最背面へ
layer change forward/backward 値          // 値だけ前へ / 後ろへ

## 値ブロック
(costume number)
(costume name)
(size)

==================================================
5. 音
==================================================

## sound
sound play "音の名前"                     // 終わるまで待つ
sound start "音の名前"                    // 待たずに鳴らす
sound stop                                // すべての音を止める

## soundeffect
soundeffect set pitch/pan 値
soundeffect change pitch/pan 値
soundeffect clear

## volume
volume set 値                             // % は書かない
volume change 値

## 値ブロック
(volume)

==================================================
6. 制御
==================================================

## wait
wait 秒
wait until <条件>

## repeat
repeat 回数 {
  命令
}
repeat forever {
  命令
}
repeat until <条件> {                     // 条件が真になるまで繰り返す
  命令
}

## if
if <条件> {
  命令
}
if <条件> {
  命令
} else {
  命令
}

## stop
stop all                                  // すべてのスクリプトを止める
stop this                                 // このスクリプトを止める
stop others                               // このスプライトの他のスクリプトを止める

## clone
clone create "スプライト名"               // そのスプライトのクローンを作る
clone my                                  // 自分自身のクローンを作る
clone delete                              // このクローンを消す

==================================================
7. 調べる
==================================================

## touch
<touch sprite "スプライト名">
<touch sprite mouse>
<touch edge>
<touch color "色">
<touch color "色" "色">                   // 1つ目の色(自分)が2つ目の色(相手)に触れた

## distance
(distance mouse)
(distance sprite "スプライト名")

## ask
ask "質問"                                // 答えが入力されるまで待つ
(ask answer)

## key
<key "キー名">

## mouse
<mouse push>
(mouse x)
(mouse y)

## drag
drag mode 1                               // ドラッグできる
drag mode 0                               // ドラッグできない

## loud
(loud)

## timer
(timer)
timer reset

## sensing (他のスプライトや背景の値を調べる)
(sensing sprite "スプライト名" of 項目)
(sensing backdrop of 項目)
  項目 : x / y / direction / costume_number / costume_name / size / volume
         変数を調べるときは  var "変数名"
         背景では backdrop_number / backdrop_name / volume / var "変数名"
  例: (sensing sprite "Sprite2" of x)
      (sensing sprite "Sprite2" of var "score")

## time
(time current year)
(time current month)
(time current day)
(time current hour)
(time current minute)
(time current second)
(time days2000)                           // 2000年1月1日からの日数

## その他
<online>
(username)

==================================================
8. 演算
==================================================

## 四則演算 (中置)
(数 + 数)
(数 - 数)
(数 * 数)
(数 / 数)

  - 優先順位は通常の算数と同じ (* と / が先、同じ強さは左から右)。
  - [ ] で囲むと先に計算できる。
  - ( ) の中には値ブロックを入れてもよい。
  例:  2*5 - 3/6
       (2 * 5 - 3 / 6)
       ([2 + 3] * 4)
       (2 * (x))                          // 値ブロックを使う例
       ((x) + (y))

## 比較 (英字で書く)
<数 gt 数>                                // 数 > 数
<数 lt 数>                                // 数 < 数
<数 eq 数>                                // 数 = 数
  例:  <(x) gt 100>
       <(2 * 5 - 3 / 6) eq 9.5>

## 論理 (前置)
<and <条件> <条件>>
<or <条件> <条件>>
<not <条件>>
  例:  <and <(x) gt 0> <(x) lt 100>>

## 文字 (関数は名前が先頭)
(join 文字 文字)
(letter 番号 文字)                        // 文字の番号番目の1文字
(length 文字)
<contains 文字 文字>                      // 1つ目の文字が2つ目の文字を含む

## 数の関数 (関数名 引数)
(mod 数 数)
(round 数)
(abs 数)
(sqrt 数)
(sin 数)
(cos 数)
(tan 数)
(asin 数)
(acos 数)
(atan 数)
(ln 数)
(log 数)
(exp 数)                                  // e の数乗
(pow10 数)                                // 10 の数乗

## random
(random 数 数)                            // 1つ目以上2つ目以下のランダムな数

==================================================
9. 変数
==================================================

(variable "変数名")
variable set "変数名" 値
variable change "変数名" 値

==================================================
10. 例
==================================================

// 旗を押すと右へ動き、端に触れたら言って止まる
when flag {
  go set xy 0 0
  repeat until <touch edge> {
    move 10
    wait 0.1
  }
  say "つきました" for 2
  stop this
}

// スペースキーを押すとスコアが増える
when key "space" {
  variable change "score" 1
  if <(variable "score") gt 9> {
    say "10点!"
  } else {
    say (join "score: " (variable "score"))
  }
}

// クローンを作って動かす
when flag {
  repeat 5 {
    clone my
    wait 1
  }
}
when clonestart {
  go set xy (random -200 200) (random -150 150)
  wait 3
  clone delete
}

==================================================
11. リスト
==================================================

リストは名前で指定する。番号は1から始まる。
番号には all / last / random も使える (使える所は下に書いた)。

list add "リスト名" 値                    // 末尾に追加
list insert "リスト名" 番号 値            // 番号の位置に挿入 (番号は last / random も可)
list replace "リスト名" 番号 値           // 番号の項目を置き換える (last / random も可)
list delete "リスト名" 番号               // 番号の項目を削除 (last / all も可)
list delete "リスト名" all                // すべて削除

## 値ブロック
(list "リスト名" item 番号)               // 番号の項目 (last / random も可)
(list "リスト名" length)                  // 項目の数
(list "リスト名" indexof 値)              // 最初に見つかった番号 (なければ 0)
<list "リスト名" contains 値>             // 項目に含まれるか

## 表示
list show "リスト名"
list hide "リスト名"

例:
  list delete "scores" all
  repeat 3 {
    list add "scores" (random 1 100)
  }
  say (list "scores" item last)

==================================================
12. 自作ブロック (関数定義)
==================================================

関数に関するコマンドは、すべて先頭に function を付ける。
function の次の単語 (define / definefast / call / arg) でコマンドの種類が決まる。
関数名は4つ目以降の位置に書くので、どんな名前 (fast, move, say など) でも使える。

## 定義
function define 関数名 引数名 引数名 ... {
  命令
}
function definefast 関数名 引数名 ... {   // 画面を更新せず一気に実行する
  命令
}

  - function define / function definefast は when と同じ最上位に書く (when の中には書けない)。
  - プログラムの開始点にはならない。呼び出されたときだけ動く。
  - 関数名・引数名は英数字と _ だけ (引用符なし)。
  - 引数がない場合は引数名を書かない。
  - 値を返す機能はない。結果は variable に入れて渡す。

## 引数の使い方
(function arg 引数名)                     // 定義の中でだけ使える値ブロック
<function arg 引数名>                     // 真偽として使う場合 (呼ぶ側が真偽を渡したとき)

## 呼び出し
function call 関数名 値 値 ...            // 引数の数・順序は define と同じにする
  - 引数には数・文字のリテラルや ( ) の値ブロックを渡せる。
  - 真偽を渡したいときは < > をそのまま書く。
  - 再帰呼び出しもできる。

例:
  function define jump height {
    go change y (function arg height)
    wait 0.2
    go change y (0 - (function arg height))
  }

  function definefast square size {
    repeat 4 {
      move (function arg size)
      direction right 90
    }
  }

  function define fast {                  // fast という名前の関数も作れる
    say "はやい!"
  }

  when key "space" {
    function call jump 50
  }
  when flag {
    function call square 100
    function call fast
  }

==================================================
13. ペン
==================================================

pen down                                  // 書き始める
pen up                                    // 書くのをやめる
pen clear                                 // 描いた線をすべて消す
pen stamp                                 // スプライトをスタンプする

## 色
pen color "色"                            // 色を決める (例: "#ff0000")
pen set color/saturation/brightness/transparency 値
pen change color/saturation/brightness/transparency 値

## 太さ
pen size set 値
pen size change 値

例:
  when flag {
    pen clear
    pen color "#0000ff"
    pen size set 3
    go set xy -100 0
    pen down
    repeat 4 {
      move 100
      direction right 90
    }
    pen up
  }

==================================================
14. 背景
==================================================

## 切り替え
backdrop set "背景名"                     // 名前で指定
backdrop set 番号                         // 数 (または値ブロック) なら番号で指定
backdrop setwait "背景名"                 // 切り替えて、受け取り側の処理が終わるまで待つ
backdrop next
backdrop previous
backdrop random

## イベント
when backdrop "背景名" { ... }            // 背景がその名前に切り替わったとき

## 値ブロック
(backdrop number)
(backdrop name)

  - 他のスプライトの背景の値を調べるときは (sensing backdrop of 項目) を使う。

例:
  when flag {
    backdrop set "start"
  }
  when backdrop "game" {
    say "スタート!" for 1
  }

==================================================
15. 未対応 (今後の拡張候補)
==================================================

  - 拡張機能 (音楽・翻訳・読み上げ・ビデオ検出など)
  - 複数ステージ/複数スプライト間の定義の共有
