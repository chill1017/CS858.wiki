The biggest issue I've had so far is that I forgot to remove ```exit(EXIT_FAILURE)``` from the end of my code. The computer does what you tell it to do...

**Recursion**

This is an extremely basic mistake. When doing something recursively/in-place/etc., make sure to put the value back in the original array! E.g., at the end of the quicksort pseudocode, I'm adding a "stick the sorted parts back together" chunk.

Maybe, actually, it's just that I'm doing this wrong. Quicksort, I think, should be sorting in place. Maybe this copying is making everything slower. We'll see. The scaling shouldn't change, though, since these copying operations are linear time and will be dominated by the nlg(n) factor. This would be a good question for recitation....

**Shrinking and growing arrays**

I didn't get into growing arrays, but I'm pretty sure I shrunk ```L``` and ```R``` via 
```
L = realloc(L, M * sizeof(unsigned long) );
R = realloc(R, N * sizeof(unsigned long) );
```
