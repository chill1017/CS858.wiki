Arrays vs pointers is troubling me again. My understanding is as follows.

**Pointers**

Pointers are nothing but memory addresses pointing to some data. They're technically integers, but that's not the best way to default to thinking about them. The syntax to declare a pointer, e.g. to an ```int```, is ```int *pointer;```. We can assign a memory address (i.e., an integer thought of in a special way) to ```pointer``` by using the ```&``` operator on an ```int```. The ```&``` operator takes in a piece of data and returns its memory address. Thus the following would make sense:
```
int num = 77;
int *pointer = &num;
```
This defines a pointer which points at the memory location of ```num```.

The ```*``` character also acts as sort of an operator with pointers. If, below the previous code, we write ```printf(%d\n", *pointer);``` we'd see the output of ```77```. So we can access the data at the location of ```pointer``` by using ```*```. This is exemplified by noticing that ```printf(%d\n", *&num);``` also gives an output of ```77```.

**Arrays**

An array declaration can be one such as ```int arr[3] = {45,99,69};``` or ```int arr[] = {45,99,69};```. In the second case the compiler automatically allocates the correct memory for ```arr```.