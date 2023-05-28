Modifications:
```
$ diff 02.6.txt~ 02.6.txt                                                                                                                                            ] lavie 3
1,4c1,6
< @prefix foaf: <http://xmlns.com/foaf/0.1/> .
<       
< _:x foaf:name "Alice" .
< _:y foaf:name "Bob" .
---
> @prefix org:   <http://example.com/ns#> .
> @prefix foaf:  <http://xmlns.com/foaf/0.1/> .
> 
> [ foaf:name  "Bob" ] .
> 
> [ foaf:name  "Alice" ] .
```

```
$ diff 02.6a.txt~ 02.6a.txt                                                                                                                                          ] lavie 3
3,4c3,4
<     xmlns:foaf="http://xmlns.com/foaf/0.1/"
<     >
---
>     xmlns:org="http://example.com/ns#"
>     xmlns:foaf="http://xmlns.com/foaf/0.1/">
```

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
