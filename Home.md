ここは私の作業用メモです。


## branches
* [main][]  -- （ほぼ）全部入り。マージの実験と私の常用バージョン
* [sort_concase][] -- パターンマッチ順をソートしてみようという試み
* ~~[unbox_small_int][] -- 小さい整数型をポインタにパックしてunboxする試み~~ マージされました
* [suppress_arglist_wrapper][] -- クロージャの実装の汚さに嫌気がさしてやった。事故ってゴミだらけ
* ~~[erase_trivial_constructors](branches-erase_trivial_constructors) -- NIL,NOTHING,ZERO,UNITといったコンストラクタをNULLに割り当ててコスト節減~~ マージされました
* [refc-sticky-value][] -- 不死データの導入と、関連する改善提案

[main]: branches-main
[sort_concase]: branches-sort_concase
[unbox_small_int]: branches-unbox_small_int
[suppress_arglist_wrapper]: branches-suppress_arglist_wrapper
[refc-sticky-value]: branches-refc-sticky-value




# やってみたい事
#### erase intToBool
ただのキャストに手間かけすぎなので消去したい。
バックエンドでの最適化の事を考えると、そもそもboolはprimitiveであるべきだと思う。

#### unboxing関係
整数の算術操作で、一旦シフトしてuint32_tに戻してから計算して、またシフトしてValue*に戻すのが気持ち悪い。
これを削減したい。ANFになっているのでASTのレベルで検出するのは難しい。AVarに型をつけるしかないのか。
操作が連続している場合にはcopから情報を戻すだけなのでいいが、少し距離が離れるともうだめになってしまう。

#### PrimOp呼び出し後のremoveReference除去
unboxされている事が明らかな場合はremoveReference呼び出しを削除できる

### Pluggable value type
　今はValueのtagはenumになっていてすべての型がハードコーディングされているが、これをpluggableにしたい。
普通にvtableをつければいいだけなのだが。

#### Value_Headerのサイズを節約
　Value_Header {int refCounter; int tag } だとヘッダのサイズが16byte。に対してint型が8byteなので
これはメモリの使用効率が三分の１しか無いという事を意味する。tagもrefCounterもこんなに大きいサイズはいらない
ので縮小するだけで空間効率が向上する。
  => [refc-sticky-value][]で解決する

#### よく使うサイズのオブジェクトをキャッシュしてフリーリスト割当する
要するに、reuse analysis を動的にやるという事に等しい。
昔は良く使ったテクニックなのだが、そういや最近見ないな。静的解析するテクニックが進歩したおかげか？

#### よく使う値を静的割当する
　erase_trivial_constructorと同じだけど、IntegertとかStringでも0,1,空文字列等、出現し易い値というものが存在する。
こういうのは事前に静的生成しておいて共有すれば割当効率が上がる。
unboxが無い場合は、小さい整数にこれを適用するとかなり効果が高い。

#### 循環参照
[不死オブジェクトの導入][refc-sticky-value]にも関係する。
mark&sweep型の2nd level GCを導入しないと無理。

#### multi threading対応
refcはmulti threadingに対応していないのをなんとかする。
* 今残ってる作りかけのゴミを削除
* idris2ではfuture baseのマルチタスクを使いたいらしいので、futureをCで実装するだけなのだが、
    * contribのコードを拝見すると、頻繁にtureadの起動/終了が発生しかねない感じになっている。つまり、
      ネイティブスレッドを使うととんでもないことになる。N-Mグリーンスレッドなんて自分で実装したくないので、
      タスクキューを作ってワーカーで回す事にしたほうがよいだろう。その場合、1)誰がタスクキューとワーカー
      の初期化をするのか 2)同じく後始末 3)タスクの中から別のタスクをwaitした時の処理の仕方。
      タスクのwaitとjoinを処理しないといけない。
    * chezscheme版はなんも考えずにfuture１つに付きスレッド一つ立ち上げてるように見えるが…これ本当に大丈夫か？

#### Cから外部schemeインタプリタにFFIできればコンパイラをRefCにコンパイルしてREPLも動くようにできるのでは？
めんどくさすぎる

#### supportライブラリのドキュメント
ソースになんのコメントも入ってない、特に、Value*が実際にはどんな型を要求しているのかのドキュメントが存在してしかるべきである。

