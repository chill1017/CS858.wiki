To test without the harness, run, e.g., the command
```
./spell-check trie ../../../cs758/data/asn5/dictionary ../../../cs758/data/asn5/dict2 outfile.txt
```

I've first just copied the list implementation to the trie function to make sure everything is compiling and running without issue. Now to start building a trie...

**First Impression**

The function ```trie_spell_check``` takes the arguments ```char *dict[], unsigned int n, FILE *wfile, FILE *outfile, unsigned int edits```. For now I'll ignore ```edits```. The flow of the program I write is probably:
* Make a trie out of ```dict``` (length of ```dict``` is ```n```)
* Iterate through ```wfile```, checking each word against the trie

**Command line argument deletion**