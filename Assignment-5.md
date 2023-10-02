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



**Implicit Topology**

Computer science has a lot of implicit topology. There are shapes to programs and data structures, but they're not always obvious. It's not drawn as a picture sometimes. For example, the control flow of ```trie_spell_check``` is as follows (```edits``` is a nonnegative integer):
```
trie_spell_check(..edits..)
|
v
check_trie(..edits..)
|
v
check_trie_edits(..edits..)   <----
|                                 |
v                                 |
check_trie_subs(..edits..)        |
|                                 |
v                                 |
try_trie_edit(..edits..)          |
|                                 |
v                                 |
check_trie_edits(..edits-1..) --->|
```

**Suggestions**

I tried to be lazy and not use a trie. Using my lazy method I got loads of duplicate suggestions. So I need to just make a trie for suggestions, add to it when I compute a suggestion, then output the contents to the file.