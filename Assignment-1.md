**First issue:**
Writing something like
```
int count_sort(int arr[], int n, int k){
    int counts[k];
    int output[n];
```
gives the error ```ISO C90 forbids variable length array 'counts' [-Werror=vla]```. ```C90``` doesn't allow "variable length arrays," so it looks like I'll have to do some dynamic memory allocation.

**First solution:**
```
int count_sort(int arr[], int n, int k){
    int *counts = malloc( k * sizeof(int) );
    int *output = malloc( n * sizeof(int) );
...
    free(counts);
    free(output);
```


**The cheat code: The Textbook!**

Follow the book's pseudocode. DUH.


**Second issue:**

It turns out my program isn't doing anything yet, other than just sorting. I need to make it write to a file. Like the assignment says. DUH.


**Second solution:**

Actually, I'm even more of an idiot than I thought. I'm a mega-meta idiot. Writing to a file is taken care of by ```do_sort```; the lines that take care of this are:
```
 ary = get_values(infile, &n, &nbits);
.
.
.
 output_from_array(outfile, ary, n);
```
What this tells me, though, is that ```do_sort``` expects our functions to modify the input array! I believe this is called "modifying in place." With this knowledge I feel confident I can finish ```counting_sort```.

