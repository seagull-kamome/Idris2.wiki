# Motivation

[PR3206](https://github.com/idris-lang/Idris2/pull/3206)で話題にだしたやつ。
冗長な判定式が生成されるのでこれを簡単に消去できればいいねという話。
こんな後段の処理系が消すだろうと思うが、簡単にできて良い効果があるならやってみても良いかもしれない。

# やった事/現状

こんな感じ。

````idris src/Compiler/CaseOpts.idr
sortCase : CExp vars -> CExp vars
sortCase = go where
  -- to care identity checker.
  -- case x of ...; [] -> []  -=>  case x of ...; [] => x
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

TODO:こんなので性能改善するわけ無いので、どれくらい劣化したかorしてないかを測りたい。

