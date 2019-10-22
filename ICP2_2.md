# Apache SparkII

### Task:
To write map reduce program for merge sort and Depth First Search in Spark.

### Features:
* Spark
* Map-Reduce
* Scala
* IntelliJ

Tasks:

1. Merge Sort Algorithm

**Merge Sort is a Divide and Conquer algorithm. It divides input array in two halves, calls itself for the two halves and then merges the two sorted halves. The merge () function is used for merging two halves. The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one.**

### Merge Sort Implementation (User Defined Function)

![](https://github.com/Hiresh12/Big-Data-Programming/blob/master/ICP9/documents/mergeSort.PNG)

### Calling Merge Sort Method from Map

![](https://github.com/Hiresh12/Big-Data-Programming/blob/master/ICP9/documents/mergeSort_Main.PNG)

Merge Sort Output:

![](https://github.com/Hiresh12/Big-Data-Programming/blob/master/ICP9/documents/MergeSort_output.PNG)

### Merge Sort Explanation

![](https://github.com/Hiresh12/Big-Data-Programming/blob/master/ICP9/documents/MergeSort_Explanation.PNG)

2. Depth-first search (DFS)

**Depth-first search (DFS) is an algorithm for traversing or searching tree or graph data structures. The algorithm starts at the root node (selecting some arbitrary node as the root node in the case of a graph) and explores as far as possible along each branch before backtracking.**

### DFS Implementation
![](https://github.com/Hiresh12/Big-Data-Programming/blob/master/ICP9/documents/DFS_Logic.PNG)

### Calling DFS from Main method
![](https://github.com/Hiresh12/Big-Data-Programming/blob/master/ICP9/documents/DFS_Main.PNG)

### DFS Input 
![](https://github.com/Hiresh12/Big-Data-Programming/blob/master/ICP9/documents/DFS_input.PNG)

### DFS Output
![](https://github.com/Hiresh12/Big-Data-Programming/blob/master/ICP9/documents/DFS_output.PNG)

### DFS Explanation
![](https://github.com/Hiresh12/Big-Data-Programming/blob/master/ICP9/documents/DFS_Explanation.PNG)

### References

* [https://medium.com/basecs/deep-dive-through-a-graph-dfs-traversal-8177df5d0f13](https://medium.com/basecs/deep-dive-through-a-graph-dfs-traversal-8177df5d0f13)
* [http://spark.apache.org/documentation](http://spark.apache.org/documentation)
* [https://www.geeksforgeeks.org/merge-sort/](https://www.geeksforgeeks.org/merge-sort/)

