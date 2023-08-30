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

**Second issue:**

It turns out my program isn't doing anything yet, other than just sorting. I need to make it write to a file. Like the assignment says. DUH.




