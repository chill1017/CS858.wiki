**To point or not to point**

Originally, my red/black tree nodes were
```
struct rbt_node {
	struct disk_location loc;
	int *color;
	struct rbt_node *left;
	struct rbt_node *right;
	struct rbt_node *p;
};
```
Now, though, I'm thinking that the color needs to be an actual integer, not a pointer to one. Similar to the ```disk_location``` field. This means I'll have to change some dereferencing syntax in my insert and delete programs, but it shouldn't be too big of an issue (I think).

**Checking red/black conditions**

CLRS says on p.342 that the logic of insertion and fixing up are such that in any case that the big while loop is entered, we know that ```z->p->p``` exists. I've inserted a few assertions along the way to check that my logic is correct. The assertions are firing, telling me that somewhere there's logic out of place. For example, the following assert fires, which is totally weird:
```
if (!r){
		make_rbt_node(loc, root);
		(*root)->color = BLACK;
	}
assert(!(r==NULL));
```
These seem to be mutually exclusive cases, which is unsettling. They must not be, though, otherwise it wouldn't be triggering.



