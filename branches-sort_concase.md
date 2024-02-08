# Motivation

[PR3206](https://github.com/idris-lang/Idris2/pull/3206)で話題にだしたやつ。
冗長な判定式が生成されるのでこれを簡単に消去できればいいねという話。
こんな後段の処理系が消すだろうと思うが、簡単にできて良い効果があるならやってみても良いかもしれない。

# やった事/現状

こんな感じ。

````idris src/Compiler/CaseOpts.idr
sortCase : CExp vars -> CExp vars
sortCase = go where
  tryErase : CExp vars -> CExp vars -> CExp vars -> CExp vars
  go : CExp vars -> CExp vars
  go exp@(CConCase fc sc [] (Just c1)) = tryErase sc c1 exp
  go exp@(CConCase fc sc alts Nothing) =
    case alts of
      [MkConAlt _ UNIT _ [] c1] => tryErase sc c1 (CConCase fc sc [] (Just c1))
      [MkConAlt _ NIL _ [] c1, a2@(MkConAlt _ CONS _ _ _)] => CConCase fc sc [a2] (Just c1)
      [a1@(MkConAlt _ CONS _ _ _), MkConAlt _ NIL _ [] c2] => CConCase fc sc [a1] (Just c2)
      [MkConAlt _ NOTHING _ [] c1, a2@(MkConAlt _ JUST _ _ _)] => CConCase fc sc [a2] (Just c1)
      [a1@(MkConAlt _ JUST _ _ _), MkConAlt _ NOTHING _ [] c2] => CConCase fc sc [a1] (Just c2)
      [MkConAlt _ ZERO _ [] c1, a2@(MkConAlt _ SUCC _ _ _)] => CConCase fc sc [a2] (Just c1)
      [a1@(MkConAlt _ SUCC _ _ _), MkConAlt _ ZERO _ [] c2] => CConCase fc sc [a1] (Just c2)
      _ => exp
  go exp = exp
  tryErase sc e1 e2 = case sc of
    CCon _ _ _ _ _ => e1
    CPrimVal _ _ => e1
    CCrash _ _ => sc
    _ => e2
````

scがExtPrimやFFIなどで副作用があるケースがあるので、単純に消してしまうのはまずいと思ったので対策してある。
(TODO: これの要否をもう少し詰めたい)

これを挿入する箇所も問題だ。こんなしょうもない事のために深いスキャンをしたくなかったので、すでに存在する深いスキャン
の出口に仕掛けてみた。`caseOfCase tm = sortCase $ go 5 tm`。まぁ、実験だしいいか…

# 残務

- RefCで無用なelse ifの生成が抑制される事は観測できたが、いくつかのテストでコケる。
  現在のidentityチェッカはこういう形のcase式を正しく処理できないらしく、identityに変換してもらえなかった。
    (TODO: identityチェッカでもconinfoを見れば良い)

# 計測

TODO:こんなので性能改善するわけ無いので、どれくらい劣化したかorしてないかを測りたい。

