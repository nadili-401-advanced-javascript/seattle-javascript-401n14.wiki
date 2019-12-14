For your assignment, go through these resources, and create a wiki entry in your fork of the class repo that summarizes the principle topic as though you were presenting the material to a 301 level student.

### Wiki Entry Ideas:

* Resources
* Read: [Insertion Sort](https://en.wikipedia.org/wiki/Insertion_sort)
* Watch: [Insertion Sort in 2 Minutes](https://www.youtube.com/watch?v=JU767SDMDvA)

**Insertion sort** is a simple sorting algorithm that builds the final sorted array (or list) one item at a time. It is much less efficient on large lists than more advanced algorithms such as quicksort, heapsort, or merge sort. 
Insertion sort iterates, consuming one input element each repetition, and growing a sorted output list. At each iteration, insertion sort removes one element from the input data, finds the location it belongs within the sorted list, and inserts it there. It repeats until no input elements remain.

Sorting is typically done in-place, by iterating up the array, growing the sorted list behind it. At each array-position, it checks the value there against the largest value in the sorted list (which happens to be next to it, in the previous array-position checked). If larger, it leaves the element in place and moves to the next. If smaller, it finds the correct position within the sorted list, shifts all the larger values up to make a space, and inserts into that correct position.

* Read: [Merge Sort](https://en.wikipedia.org/wiki/Merge_sort)
* Watch: [Merge Sort in 3 Minutes](https://www.youtube.com/watch?v=4VqmGXwpLqc)

## Merge Sort
In computer science, merge sort (also commonly spelled mergesort) is an efficient, general-purpose, comparison-based sorting algorithm. Most implementations produce a stable sort, which means that the order of equal elements is the same in the input and output. Merge sort is a divide and conquer algorithm that was invented by John von Neumann in 1945
**Conceptually, a merge sort works as follows:**

Divide the unsorted list into n sublists, each containing one element (a list of one element is considered sorted).
Repeatedly merge sublists to produce new sorted sublists until there is only one sublist remaining. This will be the sorted list.

* Read: [Quick Sort](https://en.wikipedia.org/wiki/Quicksort)
* Watch: [Quick Sort in 4 Minutes](https://www.youtube.com/watch?v=Hoixgm4-P4M)

## Quicksort
Quicksort (sometimes called partition-exchange sort) is an efficient sorting algorithm, serving as a systematic method for placing the elements of a random access file or an array in order. Developed by British computer scientist Tony Hoare in 1959[1] and published in 1961,[2] it is still a commonly used algorithm for sorting. When implemented well, it can be about two or three times faster than its main competitors, merge sort and heapsort.