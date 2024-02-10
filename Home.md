ここは私の作業用メモです。


## branches
* [main](branches-main)  -- （ほぼ）全部入り。マージの実験と私の常用バージョン
* [sort_concase](branches-sort_concase) -- パターンマッチ順をソートしてみようという試み
* [unbox_small_int](branches-unbox_small_int) -- 小さい整数型をポインタにパックしてunboxする試み
* [suppress_arglist_wrapper](branches-suppress_arglist_wrapper) -- クロージャの実装の汚さに嫌気がさしてやった。事故ってゴミだらけ
* [erase_trivial_constructors](branches-erase_trivial_constructors) -- NIL,NOTHING,ZERO,UNITといったコンストラクタをNULLに割り当ててコスト節減

# やってみたい事
### unboxing関係
整数の算術操作で、一旦シフトしてuint32_tに戻してから計算して、またシフトしてValue*に戻すのが気持ち悪い。
これを削減したい。ANFになっているのでASTのレベルで検出するのは難しい。AVarに型をつけるしかないのか。
操作が連続している場合にはcopから情報を戻すだけなのでいいが、少し距離が離れるともうだめになってしまう。


### GC
#### よく使うサイズのオブジェクトをキャッシュしてフリーリスト割当する
#### よく使う値を静的割当する
#### 循環参照

### multi threading対応
refcはmulti threadingに対応していないのをなんとかする。
* 今残ってる作りかけのゴミを削除
* idris2ではfuture baseのマルチタスクを使いたいらしいので、futureをCで実装するだけなのだが、
    * contribのコードを拝見すると、頻繁にtureadの起動/終了が発生しかねない感じになっている。つまり、
      ネイティブスレッドを使うととんでもないことになる。N-Mグリーンスレッドなんて自分で実装したくないので、
      タスクキューを作ってワーカーで回す事にしたほうがよいだろう。その場合、1)誰がタスクキューとワーカー
      の初期化をするのか 2)同じく後始末 3)タスクの中から別のタスクをwaitした時の処理の仕方。
      タスクのwaitとjoinを処理しないといけない。
    * chezscheme版はなんも考えずにfuture１つに付きスレッド一つ立ち上げてるように見えるが…これ本当に大丈夫か？

### Cから外部schemeインタプリタにFFIできればコンパイラをRefCにコンパイルしてREPLも動くようにできるのでは？
めんどくさすぎる


