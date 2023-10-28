This assignment has some neat ideas embedded in it. I'll list them in no order.

**Delta functions**

It's often useful to have baked-in ```if``` statements in the calculations you're doing. In particular, the analysis of Problem 14-11 led me to write down some scratch work that looked something like
```
deltaGtr(k[i],m)*(k[i]-m])*c +...
```
or
```
d[i] - deltaGtr(k[i-1],d[i-1])*(k[i-1] - d[i-1])
```
where we define (in analogy to $\delta_{x>y}$)
```
int deltaGtr(int x, int y)
{
  if(x>y) return 1;
  else return 0;
}
```
This could compactify some future code.




