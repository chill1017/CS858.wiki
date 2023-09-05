# Counting Sort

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

**Working**

Two big things I had to change:
1) [bit shifting](https://stackoverflow.com/questions/141525/what-are-bitwise-shift-bit-shift-operators-and-how-do-they-work) to loop over all n-bit numbers

2) Subtracting 1 in the final reassignment to get the counts correct:
```
/* fill output */
    for(i=0; i<n; i++){
        A = arr[n-i-1];
        B = counts[A];
        output[ B-1 ] = A;
        counts[ A ]--;
    }
```
Note ```B-1```.


# Radix Sort

The issues I ran into with Radix sort were of a pretty different type from the issues I had with counting sort. Once I worked out some of the syntactic issues, what I was left with was conceptual missteps. 

**Buckets, bit shifts, and masks**

I made the mistake several times of not considering a big enough chunk of bits. Instead of bit shifting by ```1 << (j*m)+i```, for instance, I started with ```1 << i```. I meant the correct thing, but I wasn't expressing the idea correctly. The machine was doing exactly what I told it to do.

**Bijections and proxy objects**

Radix sort works, in my implementation at least, through a sequence of bijections from ```arr``` onto ```digits```. Each entry has an associated digit; this array of digits is really what "gets sorted," and at the last minute you switch out ```digits``` for ```arr``` through the bijection. Here's the bijection in action. In my counting sort program, I had
```
 for(i=0; i<n; i++){
        A = arr[n-1-i];
        B = counts[A];
        aux[ B-1 ] = A;
        counts[ A ]--;
    }
```
and in Radix sort I have a very similar chunk:
```
for(i=0; i<n; i++){
            A = digits[(n-1) - i];
            B = counts[A];
            aux[ B-1 ] = arr[(n-1) - i];
            counts[ A ]--;
        }
```


**Takeaways**

* Run everything before testing formally
* scp to agate to do formal testing. Small tests locally