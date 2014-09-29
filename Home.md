# Leetcode刷题总结

一般的解题思路：

1) 当问题可以分解为相同（较小规模）的子问题时，可以考虑使用**递归**

_关于如何设计**递归函数**？_

* 排列组合： [Combinations](https://oj.leetcode.com/problems/combinations/), [Permutations](https://oj.leetcode.com/problems/permutations/)

* 螺旋矩阵： [Spiral Matrix](https://oj.leetcode.com/problems/spiral-matrix/), [Spiral Matrix II](https://oj.leetcode.com/problems/spiral-matrix-ii/)（递归的思路, 注意边界条件）

***

2) **二叉树**相关的问题，一般都可以考虑使用**递归**

_深度优先搜索 **DFS**（Depth-First Search）非递归实现可以使用**栈（stack）**作为辅助工具_

_广度优先搜索 **BFS**（Breadth-First Search）非递归实现可以使用**队列（queue）**作为辅助工具_

* 递归（recursive）与迭代（iterative）solution： [Maximum Depth of Binary Tree](https://oj.leetcode.com/problems/maximum-depth-of-binary-tree/)

* 递归：[Same Tree](https://oj.leetcode.com/problems/same-tree/)

***

3) **链表**相关的问题

4) **数组**相关的问题

* 删除有序数组中重复的元素：[Remove Duplicates from Sorted Array](https://oj.leetcode.com/problems/remove-duplicates-from-sorted-array/), [Remove Duplicates from Sorted Array II](https://oj.leetcode.com/problems/remove-duplicates-from-sorted-array-ii/), ...

* 合并两个有序数组：[Merge Sorted Array](https://oj.leetcode.com/problems/merge-sorted-array/)

_为了避免无谓的重复移动数组元素（插入/删除某个元素时）, 可以通过数组靠后的元素逐个覆盖前面的元素（时间复杂度O（N））, 从后向前合并（时间复杂度O（M+N））_

* **二分查找**（Binary Search）的一种应用：[Search in Rotated Sorted Array](https://oj.leetcode.com/problems/search-in-rotated-sorted-array/), [Search in Rotated Sorted Array II](https://oj.leetcode.com/problems/search-in-rotated-sorted-array-ii/)

***

5) **动态规划** DP（Dynamic Programming）

* 比较难，关键是要能想到状态转移方程

* [动态规划：从新手到专家](http://hawstein.com/posts/dp-novice-to-advanced.html)

例如： [Climbing Stairs](https://oj.leetcode.com/problems/climbing-stairs/)

6) **贪心**

7) **回溯**

* N皇后问题

8) **分治**

9) **二分/折半**

* 时间复杂度O(log N)

10) 其他一些**技巧性**方法

* 相同的数**异或（^）**结果为0：[Single Number](https://oj.leetcode.com/problems/single-number/)

* 循环获取整数的每一位：[Reverse Integer ](https://oj.leetcode.com/problems/reverse-integer/)

`while(x != 0)
{
int value = x % 10;
x = x / 10;
}`
