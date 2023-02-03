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

For me, this often comes up when building very similar row predicates that are passed to ``add_data_row_predicate`. 

```
for f in ['Field One', 'Field Two']:
    input_schema.add_data_row_predicate("the_table", predicate_name=f"Check for {f}",
    predicate=lambda row : some_sophisticated_value_check(row[f]))
```

What will happen here is that only "Field Two" will end up being checked. The `lambda` associated with "Check for Field One" will reference "Field Two" when it refers to `f`. (For the exact same reason that `{f() for f in bad_funcs} == {10}`.

To fix this, you just need another level of lambda abstraction, similar to the `good_funcs` fix.

```
for f in ['Field One', 'Field Two']:
    input_schema.add_data_row_predicate("the_table", predicate_name=f"Check for {f}",
    predicate=(lambda _f: lambda row : some_sophisticated_value_check(row[_f]))(f))
```
