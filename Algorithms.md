## Contents
- [ ] [Algorithm Efficiency](#algorithm-efficiency)
- [ ] [Search Algorithms](#search-algorithms)
    - [ ] [Binary Search](#binary-search)
    - [ ] [Linear Search](#linear-search)
    - [ ] [Breadth-first Search](#breadth-first-search)
    - [x] [Depth-first Search](#depth-first-search)
- [ ] [sorting Algorithms](#sorting-algorithms)
    - [ ] [Selection sort](#selection-sort)
    - [ ] [Insertion sort](#insertion-sort)
    - [ ] [Quick sort](#quick-sort)
    - [ ] [Merge sort](#merge-sort)
    - [ ] [Heap sort](#heap-sort)
    - [ ] [Tree sort](#tree-sort)
    - [ ] [Radix sort](#radix-sort)

## *Algorithm Efficiency*
#### Big O

## *Search Algorithms*
#### Binary Search
#### Linear Search
#### Breadth-first Search
A breadth-first search is a style of searching where you check every child node at the same level for your intended value before moving onto the next level of child nodes.

Taking the example graph below, the breadth-first search would traverse the nodes in order 1 through 12:

![](images/390px-Breadth-first-tree.png)

#### Depth-first Search
A depth-first search is sort of the inverse of a breadth-first search. With depth-first, you take each child branch as far as you can down the tree, then backtrack up to the last-visited parent node after reaching the end of the given branch.

Again, taking the example graph below, the breadth-first search would traverse the nodes in order 1 through 12:

![](images/Depth-first-tree.png)

My [leap frog](https://github.com/aussio/Journey-to-Dev/blob/master/array-leap-frog.py#L3-L35) code is a solid example of Deptch-first traversal at play. For each "next move" in the traversal through the array, I check if I've met my "win" conditions, and if not, I keep searching through all of my valid "next moves". If I come upon a "win" condition before I run out of moves, then the function returns True. Otherwise, I'll have traversed all possible avenues and found that I need to return False.

## *sorting Algorithms*
#### Selection Sort
#### Insertion Sort
#### Quick Sort
#### Merge Sort
With a Big(O) of `n•log2(n)+n` Merge sort is a particularly efficient sorting algorithm for large data sets. Merge sort works by splitting a given input array into two sorted halves, then traversing through each element in those two arrays and placing the smaller element into your output array. It recurses through the entire array, splitting in two again and again until each element is of length 1 or 0, then simply placing each known array in sorted order.
#### Heap Sort
#### Tree Sort
#### Radix Sort
