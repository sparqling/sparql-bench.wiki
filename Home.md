Modifications:
```
PREFIX foaf:   <http://xmlns.com/foaf/0.1/>
PREFIX org:    <http://example.com/ns#>

CONSTRUCT { ?x foaf:name ?name }
WHERE  { ?x org:employeeName ?name }
```
```
@prefix org:    <http://example.com/ns#> .

_:a  org:employeeName   "Alice" .
_:a  org:employeeId     12345 .

_:b  org:employeeName   "Bob" .
_:b  org:employeeId     67890 .
```

```
$ diff 02.6.txt~ 02.6.txt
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
$ diff 02.6a.txt~ 02.6a.txt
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
