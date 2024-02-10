# Motivation

[PR3206](https://github.com/idris-lang/Idris2/pull/3206)で話題にだしたやつ。
冗長な判定式が生成されるのでこれを簡単に消去できればいいねという話。
こんな後段の処理系が消すだろうと思うが、簡単にできて良い効果があるならやってみても良いかもしれない。

# やった事/現状

こんな感じ。

````idris src/Compiler/CaseOpts.idr
sortCase : CExp vars -> CExp vars
sortCase = go where
  -- to care for an identity checker.
  -- case x of Just y => ...; [] -> []  -=>  case x of Just y => ...; _ => x
  cmpConstr : Name -> CExp vars -> CExp vars -> Lazy (CExp vars) -> CExp vars
  cmpConstr con1 (CCon _ con2 _ _ _) sc c = if con1 == con2 then sc else c
  cmpConstr _ _ _ c = c
  --
  go : CExp vars -> CExp vars
  go exp@(CConCase fc sc [] (Just c1)) = exp
  go exp@(CConCase fc sc alts Nothing) =
    case alts of
      [MkConAlt con UNIT _ [] c1]                                => cmpConstr con c1 sc $ CConCase fc sc [] (Just c1)
      [MkConAlt con NIL _ [] c1, a2@(MkConAlt _ CONS _ _ _)]     => CConCase fc sc [a2] (Just $ cmpConstr con c1 sc c1)
      [a1@(MkConAlt _ CONS _ _ _), MkConAlt con NIL _ [] c2]     => CConCase fc sc [a1] (Just $ cmpConstr con c2 sc c2)
      [MkConAlt con NOTHING _ [] c1, a2@(MkConAlt _ JUST _ _ _)] => CConCase fc sc [a2] (Just $ cmpConstr con c1 sc c1)
      [a1@(MkConAlt _ JUST _ _ _), MkConAlt con NOTHING _ [] c2] => CConCase fc sc [a1] (Just $ cmpConstr con c2 sc c2)
      [MkConAlt con ZERO _ [] c1, a2@(MkConAlt _ SUCC _ _ _)]    => CConCase fc sc [a2] (Just $ cmpConstr con c1 sc c1)
      [a1@(MkConAlt _ SUCC _ _ _), MkConAlt con ZERO _ [] c2]    => CConCase fc sc [a1] (Just $ cmpConstr con c2 sc c2)
      _ => exp
  go exp = exp
````

　case x of _ => .... というケースはどこかの誰かが消してくれているらしいので対策の要なしと判断した。

　これを挿入する箇所も問題だ。こんなしょうもない事のために深いスキャンをしたくなかったので、すでに存在する深いスキャン
の出口に仕掛けてみた。`caseOfCase tm = sortCase $ go 5 tm`。まぁ、実験だしいいか…

# 残務

- ~~RefCで無用なelse ifの生成が抑制される事は観測できたが、いくつかのテストでコケる。
  現在のidentityチェッカはこういう形のcase式を正しく処理できないらしく、identityに変換してもらえなかった。
    (TODO: identityチェッカでもconinfoを見れば良い)~~
  => case sc of _ => []や _ => Nothingというdefault節を _ => scと読み替えれてやれば既存コードで大丈夫。

# 計測

````
 (sort_concase *%=)$ find tests/refc/ -name output.valgrind.refc.log -exec grep total -H {} \;
tests/refc/args/output.valgrind.refc.log:==18451==   total heap usage: 11,198 allocs, 11,198 frees, 227,915 bytes allocated
tests/refc/buffer/output.valgrind.refc.log:==18449==   total heap usage: 12,544 allocs, 12,539 frees, 276,465 bytes allocated
tests/refc/ccompilerArgs/output.valgrind.refc.log:==18482==   total heap usage: 20,377 allocs, 20,377 frees, 408,931 bytes allocated
tests/refc/doubles/output.valgrind.refc.log:==18461==   total heap usage: 802 allocs, 802 frees, 19,044 bytes allocated
tests/refc/garbageCollect/output.valgrind.refc.log:==18463==   total heap usage: 161 allocs, 161 frees, 7,711 bytes allocated
tests/refc/integers/output.valgrind.refc.log:==18746==   total heap usage: 207,051 allocs, 207,051 frees, 4,642,267 bytes allocated
tests/refc/issue1778/output.valgrind.refc.log:==18477==   total heap usage: 1,100,099 allocs, 1,100,099 frees, 22,405,944 bytes allocated
tests/refc/issue2424/output.valgrind.refc.log:==18604==   total heap usage: 348 allocs, 348 frees, 11,632 bytes allocated
tests/refc/issue2452/output.valgrind.refc.log:==18605==   total heap usage: 34 allocs, 34 frees, 4,665 bytes allocated
tests/refc/refc001/output.valgrind.refc.log:==18607==   total heap usage: 37 allocs, 37 frees, 4,708 bytes allocated
tests/refc/refc002/output.valgrind.refc.log:==18602==   total heap usage: 81 allocs, 81 frees, 5,412 bytes allocated
tests/refc/refc003/output.valgrind.refc.log:==18606==   total heap usage: 92 allocs, 92 frees, 5,790 bytes allocated
tests/refc/reg001/output.valgrind.refc.log:==18603==   total heap usage: 42 allocs, 42 frees, 4,869 bytes allocated
tests/refc/strings/output.valgrind.refc.log:==18708==   total heap usage: 23,637 allocs, 23,631 frees, 467,849 bytes allocated
tests/refc/prims/output.valgrind.refc.log:==18705==   total heap usage: 5,918 allocs, 5,916 frees, 122,307 bytes allocated
tests/refc/basicpatternmatch/output.valgrind.refc.log:==18707==   total heap usage: 19,644 allocs, 19,643 frees, 392,080 bytes allocated
````

