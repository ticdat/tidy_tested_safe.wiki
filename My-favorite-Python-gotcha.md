This has nothing in particular to do with `ticdat`. I just want to add this gotcha to one of my public wiki's somewhere. This one trips me up once a year or so, since I love anonymous functions and closures.

```
In [1]: bad_funcs = []

In [2]: for i in range(1, 11):
   ...:     bad_funcs.append(lambda :i)
   ...:     

In [3]: good_funcs = []

In [4]: for j in range(1, 11):
   ...:     good_funcs.append((lambda _ : lambda : _)(j))
   ...:     

In [5]: {f() for f in bad_funcs}
Out[5]: {10}

In [6]: {f() for f in good_funcs}
Out[6]: {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
```