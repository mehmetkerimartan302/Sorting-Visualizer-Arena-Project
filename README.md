Sorting Algorithm Explanations 
1. Bubble Sort 
Bubble Sort is a simple comparison-based sorting algorithm. 
It repeatedly steps through the list, compares adjacent elements, and swaps them if 
they are in the wrong order. The pass through the list is repeated until the list is sorted. 
It gets its name because smaller or larger elements "bubble" up to their correct position 
in the list with each pass. 
• Efficiency (Worst/Average Case): $O(n^2)$ 
• Best Use: Education or checking if a list is nearly sorted (where its best-case 
efficiency is $O(n)$). 
2. ️Selection Sort 
Selection Sort is an in-place comparison sorting algorithm known for its simplicity. 
It divides the input array into two parts: a sorted subarray and the remaining unsorted 
subarray. The algorithm repeatedly finds the minimum element from the unsorted 
subarray and swaps it with the element at the beginning of the unsorted subarray. The 
size of the sorted subarray grows with each iteration. 
• Efficiency (Worst/Average Case): $O(n^2)$ 
• Best Use: When memory writing is costly, as it performs the minimum number 
of swaps (exactly $n$ swaps in the worst case). 
3. Insertion Sort 
Insertion Sort builds the final sorted array one item at a time. 
It iterates through the input elements and removes one element per iteration, finds 
the place within the sorted part of the array, and inserts it there. It's similar to sorting a 
hand of playing cards. 
• Efficiency (Worst/Average Case): $O(n^2)$ 
• Best Use: Sorting very small arrays or when input data is mostly sorted.

--------------------------------------------------------------------------------------------------


Algorithms,     (n),        (Comparisons),                       (Swaps),           (ms)
Bubble Sort,    50,             1225,                             1180,            3.5 ms
Selection Sort, 50,             1225,                             49,              2.8 ms
Insertion Sort, 50,             650,                              600,             1.9 ms
