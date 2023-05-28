Modifications:
* `02.6.txt~` is modified into `02.6.txt`
* `02.6a.txt~` is modified into `02.6a.txt`

Test:
```
$ spang-bench -sT *.rq
valid   name
true    02.1.rq
true    02.2.rq
...
false   02.4.rq
...
```

Issues
* Test for `8.3.3` is not true in Jena `sparql`.
* The query `9.4.rq` seems invalid.
