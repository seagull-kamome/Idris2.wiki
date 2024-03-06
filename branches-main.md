
# 1st try

missing-containersのベンチマークをとってみた。

この性能差よ。もう純粋に遅い。

```
2024/03/06_15:19:14 seagull@penguin:~/Projects/idris2-missing-containers
 (master *%=)$ pack --cg refc test missing-containers
Starting to test idris2-missing-containers
# testHashMap
> ✓✓✓
# benchmarkHashMap
dict: 985690
words: 98569
write: duration: 9s 0ns/985690
read: duration: 1s 0ns/98569
Done
2024/03/06_15:19:31 seagull@penguin:~/Projects/idris2-missing-containers
 (master *%=)$ pack --cg chez test missing-containers
Starting to test idris2-missing-containers
# testHashMap
> ✓✓✓
# benchmarkHashMap
dict: 985690
words: 98569
write: duration: 3s 733497803ns/985690
read: duration: 0s 292225735ns/98569
Done
```

こちはプロファイリング結果の先頭の方。
この計測は32bitのunboxingと、定数の静的生成までをマージ済のコンパイラで計測した。

trampolineが一番長いのは（こいつが積み上がったクロージャを評価してるから）当然。
newReference/removeReferenceはだいぶ軽くしたけど、そもそも呼び出し回数減らさないとだめだよなぁ。

クロージャに複数の引数を適用する時に、apply_closureを何度も呼び出してるから、その所為で無駄なmallocと
コピーが何度も発生しているはず。これを減らしてみるか。

```
Flat profile:

Each sample counts as 0.01 seconds.
  %   cumulative   self              self     total           
 time   seconds   seconds    calls  ms/call  ms/call  name    
 16.45      0.90     0.90                             idris2_trampoline
 13.90      1.66     0.76                             newReference
 11.52      2.29     0.63                             removeReference
  7.68      2.71     0.42                             idris2_makeClosure
  4.75      2.97     0.26                             idris2_apply_closure
  3.11      3.14     0.17 10251454     0.00     0.00  Data_Hashable_n___parenOpen4738_comma_5246_parenClose_step
  2.74      3.29     0.15                             newConstructor
  2.19      3.41     0.12                             _init
  2.19      3.53     0.12 11335741     0.00     0.00  Prelude_Types_foldl_Foldable_List
  1.92      3.64     0.11 10251454     0.00     0.00  Data_Hashable_hash_Hashable_Char
  1.92      3.74     0.11  1083237     0.00     0.00  Data_Container_Internal_IOHashSet_runIOHashSet_1
  1.46      3.82     0.08  1084261     0.00     0.00  Main_n___parenOpen4719_comma_4745_parenClose_go
```


