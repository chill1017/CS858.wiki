**Goal**: understand the flags ```-ansi```, ```-pedantic```, ```-Wall```, and ```-Werror``` flags to ```gcc```. 

First impressions are that there are making sure that our code is really perfect. One of these flags is turning every warning into an error. That's good. High standards.

**Syntax**

Some C syntax of note is that declarations cannot be mixed with code. In a given program, all the declarations must be at the top. This includes declarations inside of ```for``` loops. Something like ```for(int i=0;...``` won't fly. It must be along the lines of
```
int i;
.
.
.
for(i=0;...
```