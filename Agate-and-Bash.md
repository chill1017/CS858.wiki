**Bash Things**

```cd ~/.ssh``` for shortcut to ```agate```

```alias algo='cd ~/Documents/UNH/Fall23/CS858'``` for shortcut to directory

We need to use ```agate``` for this class. Here's what I've learned about how to use this computer so far. First off, connect by the command
```
ssh ckh1017@agate.cs.unh.edu
```
and then enter the normal UNH password. Now everything will be done on their machine. The same commands will work as usual. Play away!

**File Transfer**

From my local machine, say I want to transfer a file to ```agate```. Use, e.g., the command(s)
```
scp ./subsets.c ckh1017@agate.cs.unh.edu:
scp ./build.sh ckh1017@agate.cs.unh.edu:
```
and then enter your UNH password when prompted. To copy in the other direction (still being typed into my local machine, _not_ through an ```ssh``` port!) use, e.e., the command
```
scp ckh1017@agate.cs.unh.edu:/home/csu/ckh1017/testfile.txt ./
```


**Testing**

As suggested by Devin, use the command
```
./sort-harness -a radix -a counting -a system_quick ~cs758/data/asn1/ints-16bits-1?(0)?(0)?(0)?(0)?(0)-*.dat -o plot.png
```


**Assignment Submissions**

When submitting an assignment use, e.g., the command ```scp -r ~/Documents/UNH/Fall23/CS858/asst1/ ckh1017@agate.cs.unh.edu:~```. This will copy, in this case, the directory ```asst1``` to ```/home/csu/ckh1017```, the location that I land in when I first ```ssh``` into agate.

Additionally, ```sort-harness``` and ```sort-ints-reference``` need to be present and executable when testing (i.e., when using the command ```./sort-harness ...```).