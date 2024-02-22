マージされました

## Motivation

　NIL, NOTHING, ZEROそれにUNITのために一々コンストラクタをmallocするのがキモい。
サポートコードでコイツらを生成するのもめんどい。
普通にNULLに割り当てればいいじゃん。

NiiやNothingなんて山ほど出現するんだし、結構な節約になるはず。

## やったこと

　割り当てた。リストを操作するサポートコードにも手をいれた。

## 残務

* if (NULL == var_1) { ... } else if (NULL != var_1) { ... }というキモいコードが生成される。
  Cコンパイラが除去してくれるし、まいっか。消すのは簡単で、単にcaseのalt節を並び替えてNILやNOTHINGを
  default節に移動すればよい。そして、そのような簡略化はRefCに限らずあちこちで有用なはずなので、バックエンドに
  やらせずにもう少し上流で解決するべき。
* ~~Precise reference countingのマージによって壊れる予定。NULLが２つ必要かも。~~ 平気だった
* if (NULL == var_0) { .... removeReference(var_0); ...} といった無駄なコードが出てくるので、これを除去する。

## 計測

### reuse analysis 導入前

``` shell
# upstream/main c74f54c1222123906616dcf51a9aba5ef0b9b4e9
 ((c74f54c12...) %)$ find tests/refc/ -name output.valgrind.refc.log -exec grep total -H {} \;
tests/refc/args/output.valgrind.refc.log:==10476==   total heap usage: 11,198 allocs, 11,198 frees, 227,915 bytes allocated
tests/refc/buffer/output.valgrind.refc.log:==10487==   total heap usage: 12,544 allocs, 12,539 frees, 276,465 bytes allocated
tests/refc/ccompilerArgs/output.valgrind.refc.log:==10504==   total heap usage: 20,377 allocs, 20,377 frees, 408,931 bytes allocated
tests/refc/doubles/output.valgrind.refc.log:==10491==   total heap usage: 802 allocs, 802 frees, 19,044 bytes allocated
tests/refc/garbageCollect/output.valgrind.refc.log:==10477==   total heap usage: 161 allocs, 161 frees, 7,711 bytes allocated
tests/refc/integers/output.valgrind.refc.log:==10790==   total heap usage: 207,051 allocs, 207,051 frees, 4,642,267 bytes allocated
tests/refc/issue1778/output.valgrind.refc.log:==10475==   total heap usage: 1,100,099 allocs, 1,100,099 frees, 22,405,944 bytes allocated
tests/refc/issue2424/output.valgrind.refc.log:==10573==   total heap usage: 348 allocs, 348 frees, 11,632 bytes allocated
tests/refc/issue2452/output.valgrind.refc.log:==10592==   total heap usage: 34 allocs, 34 frees, 4,665 bytes allocated
tests/refc/refc001/output.valgrind.refc.log:==10596==   total heap usage: 37 allocs, 37 frees, 4,708 bytes allocated
tests/refc/refc002/output.valgrind.refc.log:==10593==   total heap usage: 81 allocs, 81 frees, 5,412 bytes allocated
tests/refc/refc003/output.valgrind.refc.log:==10600==   total heap usage: 92 allocs, 92 frees, 5,790 bytes allocated
tests/refc/reg001/output.valgrind.refc.log:==10610==   total heap usage: 42 allocs, 42 frees, 4,869 bytes allocated
tests/refc/strings/output.valgrind.refc.log:==10715==   total heap usage: 23,637 allocs, 23,631 frees, 467,849 bytes allocated
tests/refc/prims/output.valgrind.refc.log:==10709==   total heap usage: 5,918 allocs, 5,916 frees, 122,307 bytes allocated
tests/refc/basicpatternmatch/output.valgrind.refc.log:==10713==   total heap usage: 19,644 allocs, 19,643 frees, 392,080 bytes allocated````
```

``` shell
# origin/erase_trivial_constuctors de614ea26a3e2215eb8b32ba30bfe309bf81a10d
 (erase_trivial_constructors %=)$ find tests/refc/ -name output.valgrind.refc.log -exec grep total -H {} \;
tests/refc/args/output.valgrind.refc.log:==14281==   total heap usage: 9,413 allocs, 9,413 frees, 195,972 bytes allocated
tests/refc/buffer/output.valgrind.refc.log:==14297==   total heap usage: 11,237 allocs, 11,232 frees, 253,912 bytes allocated
tests/refc/ccompilerArgs/output.valgrind.refc.log:==14282==   total heap usage: 17,129 allocs, 17,129 frees, 350,861 bytes allocated
tests/refc/doubles/output.valgrind.refc.log:==14287==   total heap usage: 758 allocs, 758 frees, 18,395 bytes allocated
tests/refc/garbageCollect/output.valgrind.refc.log:==14286==   total heap usage: 149 allocs, 149 frees, 7,505 bytes allocated
tests/refc/integers/output.valgrind.refc.log:==14540==   total heap usage: 192,889 allocs, 192,889 frees, 4,389,326 bytes allocated
tests/refc/issue1778/output.valgrind.refc.log:==14298==   total heap usage: 1,100,095 allocs, 1,100,095 frees, 22,405,885 bytes allocated
tests/refc/issue2424/output.valgrind.refc.log:==14423==   total heap usage: 328 allocs, 328 frees, 11,332 bytes allocated
tests/refc/issue2452/output.valgrind.refc.log:==14425==   total heap usage: 34 allocs, 34 frees, 4,665 bytes allocated
tests/refc/refc001/output.valgrind.refc.log:==14422==   total heap usage: 37 allocs, 37 frees, 4,708 bytes allocated
tests/refc/refc002/output.valgrind.refc.log:==14427==   total heap usage: 75 allocs, 75 frees, 5,316 bytes allocated
tests/refc/refc003/output.valgrind.refc.log:==14424==   total heap usage: 88 allocs, 88 frees, 5,731 bytes allocated
tests/refc/reg001/output.valgrind.refc.log:==14426==   total heap usage: 42 allocs, 42 frees, 4,869 bytes allocated
tests/refc/strings/output.valgrind.refc.log:==14490==   total heap usage: 20,056 allocs, 20,050 frees, 404,101 bytes allocated
tests/refc/prims/output.valgrind.refc.log:==14499==   total heap usage: 4,994 allocs, 4,992 frees, 105,835 bytes allocated
tests/refc/basicpatternmatch/output.valgrind.refc.log:==14505==   total heap usage: 16,750 allocs, 16,749 frees, 341,908 bytes allocated
```

### reuse analysis 導入後
```
 (erase_trivial_constructors *+$%=|MERGING)$ find tests/refc/ -name output.valgrind.refc.log -exec grep total -H {} \;
tests/refc/args/output.valgrind.refc.log:==21542==   total heap usage: 9,413 allocs, 9,413 frees, 195,972 bytes allocated
tests/refc/buffer/output.valgrind.refc.log:==21541==   total heap usage: 11,237 allocs, 11,232 frees, 253,912 bytes allocated
tests/refc/ccompilerArgs/output.valgrind.refc.log:==21572==   total heap usage: 17,107 allocs, 17,107 frees, 349,981 bytes allocated
tests/refc/doubles/output.valgrind.refc.log:==21546==   total heap usage: 758 allocs, 758 frees, 18,395 bytes allocated
tests/refc/garbageCollect/output.valgrind.refc.log:==21543==   total heap usage: 149 allocs, 149 frees, 7,505 bytes allocated
tests/refc/integers/output.valgrind.refc.log:==22288==   total heap usage: 191,989 allocs, 191,989 frees, 4,353,326 bytes allocated
tests/refc/issue1778/output.valgrind.refc.log:==21539==   total heap usage: 1,100,095 allocs, 1,100,095 frees, 22,405,885 bytes allocated
tests/refc/issue2424/output.valgrind.refc.log:==21800==   total heap usage: 328 allocs, 325 frees, 11,332 bytes allocated
tests/refc/issue2452/output.valgrind.refc.log:==21930==   total heap usage: 34 allocs, 34 frees, 4,665 bytes allocated
tests/refc/refc001/output.valgrind.refc.log:==21933==   total heap usage: 37 allocs, 37 frees, 4,708 bytes allocated
tests/refc/refc002/output.valgrind.refc.log:==21932==   total heap usage: 75 allocs, 75 frees, 5,316 bytes allocated
tests/refc/refc003/output.valgrind.refc.log:==21934==   total heap usage: 88 allocs, 88 frees, 5,731 bytes allocated
tests/refc/reg001/output.valgrind.refc.log:==21931==   total heap usage: 42 allocs, 42 frees, 4,869 bytes allocated
tests/refc/strings/output.valgrind.refc.log:==22232==   total heap usage: 20,056 allocs, 20,052 frees, 404,101 bytes allocated
tests/refc/prims/output.valgrind.refc.log:==22230==   total heap usage: 4,994 allocs, 4,979 frees, 105,835 bytes allocated
tests/refc/basicpatternmatch/output.valgrind.refc.log:==22231==   total heap usage: 16,750 allocs, 16,749 frees, 341,908 bytes allocated
```
