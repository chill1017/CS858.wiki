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