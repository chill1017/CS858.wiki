Random note that I can't seem to remember: When iterating through a linked list, you only need to have _ONE_ variable at a time; at the end of the statement in the ```while``` loop, just say ```this = this->next``` or whatever. There's no need to keep a ```next``` around.

**Allocating multi-dimensional arrays**

In order to be as memory-leak-free as possible, allocate multi-d arrays as in [this post](https://stackoverflow.com/questions/2306172/malloc-a-3-dimensional-array-in-c). 