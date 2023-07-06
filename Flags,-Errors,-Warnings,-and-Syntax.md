**Goal**: understand the flags ```-ansi```, ```-pedantic```, ```-Wall```, and ```-Werror``` flags to ```gcc```. 

First impressions are that there are making sure that our code is really perfect. One of these flags is turning every warning into an error. That's good. High standards.

**Syntax and C90 Particularities**

Some C syntax of note is that declarations cannot be mixed with code. In a given program, all the declarations must be at the top. This includes declarations inside of ```for``` loops. Something like ```for(int i=0;...``` won't fly. It must be along the lines of
```
int i;
.
.
.
for(i=0;...
```

Here's something else of note about C90. Working with arrays is very particular.
* Arrays cannot be of "variable length".
* There is no built in array size operation. But there's _one clever trick_ to get around it.

So here's how a declaration of an array and figuring out its size goes in C90:
```
int N;
int arr[] = {0,1,7,0,8,2,6,2,7,0,0,1,7,0,8,2,6,2,7,0};
N = sizeof(arr) / sizeof( arr[0] );
```
That third line makes the following calculation: "How much memory does the whole array use? And how much memory does one entry use? Divide those numbers to determine how many entries there are." Clever. Something to get used to.