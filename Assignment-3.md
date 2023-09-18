**Pointers**

```->``` vs ```.``` notation. ```char *``` are strings; ```char **``` are pointers to strings. If ```myStruct *ptr``` is a pointer to a struct, then ```ptr->field``` means "go into the structure pointed to and extract ```field```.

```*``` vs ```&```

**Small Errors**
FOLLOW THE SKELETON CODE!

**Valgrind**

Add ```-g``` flag in the makefile, compile, then run, eg,
```
valgrind --track-origins=yes --dsymutil=yes ./babble_debug hashtable bad 50 < tiny.txt
```

