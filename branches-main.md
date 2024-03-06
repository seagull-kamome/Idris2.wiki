
この性能差よ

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