# Leetcode刷题总结

一般的解题思路：

1) 当问题可以分解为相同（较小规模）的子问题时，可以考虑使用**递归**

_关于如何设计**递归函数**？_

**stackoverflow**：[How to perform a recursive search?](http://stackoverflow.com/questions/9304469/how-to-perform-a-recursive-search/9314805#9314805)

    Result M(Problem prob)
    {
        if (<problem can be solved easily>)
            return <easy solution>;
        // The problem cannot be solved easily.
        Problem smaller1 = <reduce problem to smaller problem>
        Result result1 = M(smaller1);
        Problem smaller2 = <reduce problem to smaller problem>
        Result result2 = M(smaller2);
        ...
        Result finalResult = <combine all results of smaller problem to solve large problem>
        return finalResult;
    }

* [Unique Binary Search Trees II](https://oj.leetcode.com/problems/unique-binary-search-trees-ii/)

* 排列组合： [Combinations](https://oj.leetcode.com/problems/combinations/), [Permutations](https://oj.leetcode.com/problems/permutations/)

* 螺旋矩阵： [Spiral Matrix](https://oj.leetcode.com/problems/spiral-matrix/), [Spiral Matrix II](https://oj.leetcode.com/problems/spiral-matrix-ii/)（递归的思路, 注意边界条件）

***

2) **二叉树**相关的问题，一般都可以考虑使用**递归**

  **递归（recursive）与迭代（iterative）solution !**

* _深度优先搜索 **DFS**（Depth-First Search）：非递归实现可以使用**栈（stack）**作为辅助工具_

  例题：[Path Sum](https://oj.leetcode.com/problems/path-sum/), 
  [Path Sum II](https://oj.leetcode.com/problems/path-sum-ii/), 
  [Maximum Depth of Binary Tree](https://oj.leetcode.com/problems/maximum-depth-of-binary-tree/), 
  [Minimum Depth of Binary Tree](https://oj.leetcode.com/problems/minimum-depth-of-binary-tree/)

* _广度优先搜索 **BFS**（Breadth-First Search）：非递归实现可以使用**队列（queue）**作为辅助工具_

* 递归：[Same Tree](https://oj.leetcode.com/problems/same-tree/), 
  [Convert Sorted Array to Binary Search Tree](https://oj.leetcode.com/problems/convert-sorted-array-to-binary-search-tree/), 
  [Convert Sorted List to Binary Search Tree](https://oj.leetcode.com/problems/convert-sorted-list-to-binary-search-tree/)

* **前序遍历**（Preorder）：[Binary Tree Preorder Traversal](https://oj.leetcode.com/problems/binary-tree-preorder-traversal/)，
递归解法很简单就不说了，迭代解法借助stack来实现，也很简单，取出栈顶节点，并将其右、左子节点压栈。

* **中序遍历**（Inorder）：[Binary Tree Inorder Traversal](https://oj.leetcode.com/problems/binary-tree-inorder-traversal/)，
迭代解法，不断遍历非空左子节点并压栈，然后取出栈顶节点，访问其右子节点

* **后序遍历**（Postorder）：[Binary Tree Postorder Traversal](https://oj.leetcode.com/problems/binary-tree-postorder-traversal/)

***

3) **链表**相关的问题

* **链表**中的元素只能是**顺序访问**的。

  例题：[Partition List ](https://oj.leetcode.com/problems/partition-list/)（**Two Pointers** / 双指针问题）

  链表反转：[Reverse Linked List II](https://oj.leetcode.com/problems/reverse-linked-list-ii/)（仔细分析可以发现规律）

***

4) **数组**相关的问题

* **数组**中的元素可以根据位置下标进行**随机访问**。

* 删除有序数组中重复的元素：[Remove Duplicates from Sorted Array](https://oj.leetcode.com/problems/remove-duplicates-from-sorted-array/), [Remove Duplicates from Sorted Array II](https://oj.leetcode.com/problems/remove-duplicates-from-sorted-array-ii/), ...

* 合并两个有序数组：[Merge Sorted Array](https://oj.leetcode.com/problems/merge-sorted-array/)

_为了避免无谓的重复移动数组元素（插入/删除某个元素时）, 可以通过数组靠后的元素逐个覆盖前面的元素（时间复杂度O（N））, 从后向前合并（时间复杂度O（M+N））_

* **二分查找**（Binary Search）的一种应用：[Search in Rotated Sorted Array](https://oj.leetcode.com/problems/search-in-rotated-sorted-array/), [Search in Rotated Sorted Array II](https://oj.leetcode.com/problems/search-in-rotated-sorted-array-ii/)

***

5) **字符串**相关的问题

  例如：[Longest Common Prefix](https://oj.leetcode.com/problems/longest-common-prefix/), 
  [Count and Say](https://oj.leetcode.com/problems/count-and-say/)

  字符串转整数：[String to Integer (atoi)](https://oj.leetcode.com/problems/string-to-integer-atoi/)
（去除开头的white-space字符；系统调用**isdigit()**, **isspace()**等）

* C/C++中**字符串**是以字符 **'\0'** 结尾，这是在字符串处理中可以加以利用的特点！

* 相同类型的问题（**Hash Table**, **Two Pointers**）：[Longest Substring Without Repeating Characters](https://oj.leetcode.com/problems/longest-substring-without-repeating-characters/), [Substring with Concatenation of All Words](https://oj.leetcode.com/problems/substring-with-concatenation-of-all-words/)

***

6) **动态规划** DP（**Dynamic Programming**）

* 比较难，关键是要能想到状态转移方程

* [动态规划：从新手到专家](http://hawstein.com/posts/dp-novice-to-advanced.html)

  **一维DP**： [Climbing Stairs](https://oj.leetcode.com/problems/climbing-stairs/), 
  [Unique Binary Search Trees ](https://oj.leetcode.com/problems/unique-binary-search-trees/), 
  [Unique Paths](https://oj.leetcode.com/problems/unique-paths/), 
  [Minimum Path Sum](https://oj.leetcode.com/problems/minimum-path-sum/), 

  [Best Time to Buy and Sell Stock](https://oj.leetcode.com/problems/best-time-to-buy-and-sell-stock/), 
  [Best Time to Buy and Sell Stock III](https://oj.leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/)

  **二维DP**： [Edit Distance ](https://oj.leetcode.com/problems/edit-distance/),
  [Distinct Subsequences](https://oj.leetcode.com/problems/distinct-subsequences/)

***

7) **贪心**

* 例如：[Best Time to Buy and Sell Stock II](https://oj.leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/)

***

8) **回溯**（**Backtracking**）

* N皇后问题（[N-Queens](https://oj.leetcode.com/problems/n-queens/), [N-Queens II](https://oj.leetcode.com/problems/n-queens-ii/)）, [Sudoku Solver](https://oj.leetcode.com/problems/sudoku-solver/)都是相同的解法套路！

  例题：[Subsets](https://oj.leetcode.com/problems/subsets/), 
[Subsets II](https://oj.leetcode.com/problems/subsets-ii/)

***

9) **分治**

***

10) **二分/折半**

* 时间复杂度O(log N)

* **Binary Search**（元素必须是已经排序的）：[Search for a Range](https://oj.leetcode.com/problems/search-for-a-range/) （两次二分）

* 求**x**(double)**的n**(int)**次方**：[Pow(x, n)](https://oj.leetcode.com/problems/powx-n/)
  
  求平方根：[Sqrt(x)](https://oj.leetcode.com/problems/sqrtx/)
（另一种数学解法：[牛顿迭代](http://www.2cto.com/kf/201206/137256.html)）

  **避免大量的重复计算**，时间复杂度从**O(N)**降到**O(lgN)**

* 二分查找的应用：[Median of Two Sorted Arrays](https://oj.leetcode.com/problems/median-of-two-sorted-arrays/), 这个问题可以延伸为 [Find the k-th Smallest Element in the Union of Two Sorted Arrays](http://leetcode.com/2011/01/find-k-th-smallest-element-in-union-of.html)


***

11) **Hash表** 和 **Two Pointers**

  几道相同类型的题目：[Two Sum ](https://oj.leetcode.com/problems/two-sum/), 
[3Sum ](https://oj.leetcode.com/problems/3sum/), 
[3Sum Closest ](https://oj.leetcode.com/problems/3sum-closest/), 
[4Sum ](https://oj.leetcode.com/problems/4sum/)

  **Hash Table:** [Anagrams](https://oj.leetcode.com/problems/anagrams/) (关于字符串hash：[各种字符串Hash函数比较](https://www.byvoid.com/blog/string-hash-compare))

***

12) **图**

* 无向图的遍历：[Clone Graph](https://oj.leetcode.com/problems/clone-graph/)

***

13) **数据结构**

* [LRU Cache](https://oj.leetcode.com/problems/lru-cache/)（**Hash Map + 双向链表**）

  1. [如何用C++实现一个LRU Cache](http://www.hawstein.com/posts/lru-cache-impl.html)
  2. [Implement LRU Cache](http://www.geeksforgeeks.org/implement-lru-cache/)
  3. [LRU cache implementation in C++](http://timday.bitbucket.org/lru.html)

***

14) 一些常见的**排序算法**

| Sorting Algorithm | Best     |  Average | Worst    |
| ----------------- |:--------:|:--------:|---------:|
| QuickSort         | O(nlogn) | O(nlogn) | O(n^2)   |
| MergeSort         | O(nlogn) | O(nlogn) | O(nlogn) |
| HeapSort          | O(nlogn) | O(nlogn) | O(nlogn) |

[三种线性排序算法 计数排序、桶排序与基数排序](https://www.byvoid.com/blog/sort-radix)

***

15) 其他一些**技巧性**方法

* 相同的数**异或（^）**结果为0：[Single Number](https://oj.leetcode.com/problems/single-number/)

* 循环获取整数的每一位：[Reverse Integer ](https://oj.leetcode.com/problems/reverse-integer/)

        while(x != 0) {
            int value = x % 10;
            x = x / 10;
        }

* double类型数据与0进行比较：

        if( fabs(double_number) < 10e-7 ) {
            ......
        }