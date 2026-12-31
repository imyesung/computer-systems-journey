# Computer Systems Journey

From bits to operating systems: [CS:APP](./01-csapp/), [data structures](./02-datastructures-java/), and [experiments](./03-experiments/).

## Experiments

| Comparison | Code and analysis |
| --- | --- |
| **Insertion order**<br>AVL, splay, and B-trees | [Notebook][tree-notebook] / [C benchmark][tree-bench] / [Timings (CSV)][tree-times] |
| **Search**<br>Linear array scan vs. binary search tree | [C benchmark][search-bench] / [Annotated source (PDF)][search-notes] |
| **Quadratic sorts**<br>Selection, bubble, and insertion sort | [Notebook][sort-notebook] / [Python model][sort-model] / [Estimates (CSV)][sort-times]<br>Plots: [Linear][linear] / [Zoom][zoom] / [Log-log][log-log] / [Normalized][normalized] |

## Search trees in C

| Source | Reference | Demos and tests |
| --- | --- | --- |
| **[AVL tree][avl-c]** | [Header][avl-h] / [Rotations (PDF)][avl-pdf] / [Build guide][avl-guide] | [Rebuild a BST and check balance][avl-demo] |
| **[Splay tree][splay-c]** | [Header][splay-h] / [Exercises (PDF)][splay-pdf] | [Search for 15, then delete 20][splay-demo] |
| **[B-tree][btree-c]** | [Header and invariants][btree-h] | [Deletion tests and timing runs][btree-tests] |

## Java implementations

| Topic | Code |
| --- | --- |
| **Circular doubly linked list** | [Failure in `add()`][list-bug] / [Fix with a null check][list-fix] |
| **Sorting** | [Merge sort with alternating buffers][merge] / [Bucket sort without lists][bucket] |
| **HashMap with array chaining** | [ArrayList buckets][map-list] / [Custom array buckets][map-array] / [Demo][map-demo] / [Run guide][map-guide]<br>Supporting classes: [DynamicArray][dynamic-array] / [Entry][entry] |

## Notes and exercises

| Topic | Material |
| --- | --- |
| **CS:APP** | [Comparing x86-64 instruction sizes (assembly)][zeroing] |
| **Data structures** | [Interfaces, invariants, and modularity][structures] |
| **Recursion and induction** | [Exercises and call traces][recursion] |
| **Priority queues and heaps** | [Max-heap exercises][heaps] / [Tree depth (JPG)][depth] / [Asymptotic notation (PDF)][asymptotics] |

[tree-notebook]: ./02-datastructures-java/11-self-balancing-bst/tree-performance-comparison/tree_performance_comparison.ipynb
[tree-bench]: ./02-datastructures-java/11-self-balancing-bst/tree-performance-comparison/tree_benchmark.c
[tree-times]: ./02-datastructures-java/11-self-balancing-bst/tree-performance-comparison/tree_benchmark_results.csv
[search-notes]: ./03-experiments/bst_vs_array_benchmark.pdf
[search-bench]: ./03-experiments/bst_vs_array_benchmark.c
[sort-notebook]: ./02-datastructures-java/09-sort/sorting_basic.ipynb
[sort-model]: ./02-datastructures-java/09-sort/content/quadratic_sorts_benchmark_plot.py
[sort-times]: ./02-datastructures-java/09-sort/content/quadratic_sorts_times.csv
[linear]: ./02-datastructures-java/09-sort/content/quadratic_sorts_plot_linear.png
[zoom]: ./02-datastructures-java/09-sort/content/quadratic_sorts_linear_zoom.png
[log-log]: ./02-datastructures-java/09-sort/content/quadratic_sorts_plot_loglog.png
[normalized]: ./02-datastructures-java/09-sort/content/quadratic_sorts_quadratic_check.png

[avl-pdf]: ./02-datastructures-java/11-self-balancing-bst/avl-tree_rotations_exercises.pdf
[avl-guide]: ./02-datastructures-java/11-self-balancing-bst/avl-tree-c/README.md
[avl-c]: ./02-datastructures-java/11-self-balancing-bst/avl-tree-c/src/avl_tree.c
[avl-h]: ./02-datastructures-java/11-self-balancing-bst/avl-tree-c/src/avl_tree.h
[avl-demo]: ./02-datastructures-java/11-self-balancing-bst/avl-tree-c/src/main.c
[splay-pdf]: ./02-datastructures-java/11-self-balancing-bst/splay-trees-exercises.pdf
[splay-c]: ./02-datastructures-java/11-self-balancing-bst/splay-tree-c/splay_tree.c
[splay-h]: ./02-datastructures-java/11-self-balancing-bst/splay-tree-c/splay_tree.h
[splay-demo]: ./02-datastructures-java/11-self-balancing-bst/splay-tree-c/main.c
[btree-h]: ./02-datastructures-java/11-self-balancing-bst/b-tree-c/b-tree.h
[btree-c]: ./02-datastructures-java/11-self-balancing-bst/b-tree-c/b-tree.c
[btree-tests]: ./02-datastructures-java/11-self-balancing-bst/b-tree-c/main.c

[list-bug]: ./02-datastructures-java/05-list/ExceptionTest.java
[list-fix]: ./02-datastructures-java/05-list/ExceptionTestFixed.java
[merge]: ./02-datastructures-java/09-sort/OptimizedMergeSort.java
[bucket]: ./02-datastructures-java/09-sort/BucketSortListFree.java
[map-list]: ./03-experiments/hashmap-java/ArrayListHashMap.java
[map-array]: ./03-experiments/hashmap-java/DynamicArrayHashMap.java
[map-demo]: ./03-experiments/hashmap-java/HashMapTest.java
[map-guide]: ./03-experiments/hashmap-java/README.md
[dynamic-array]: ./03-experiments/hashmap-java/DynamicArray.java
[entry]: ./03-experiments/hashmap-java/Entry.java

[zeroing]: ./01-csapp/03-machine-level-representation/compare_zeroing_sizes.s
[structures]: ./02-datastructures-java/01-datastructures/notes.md
[recursion]: ./02-datastructures-java/02-recursion-inductive-thinking/exercises.md
[heaps]: ./02-datastructures-java/08-priority-queue-and-heap/exercises.md
[depth]: ./02-datastructures-java/08-priority-queue-and-heap/tree-depth-and-terminology.jpg
[asymptotics]: ./02-datastructures-java/08-priority-queue-and-heap/asymptotic-notation-examples.pdf
