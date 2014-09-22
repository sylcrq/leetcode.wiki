# Leetcode刷题总结

一般的解题思路：

1) 当问题可以分解为相同（较小规模）的子问题时，可以考虑使用**递归**

* 关于如何设计**递归函数**？

例如：[Combinations](https://oj.leetcode.com/problems/combinations/), [Permutations](https://oj.leetcode.com/problems/permutations/),

2) **二叉树**相关的问题，一般都可以考虑使用**递归**

* 深度优先搜索 DFS（Depth-First Search）非递归实现可以使用**栈（stack）**作为辅助工具

* 广度优先搜索 BFS（Breadth-First Search）非递归实现可以使用**队列（queue）**作为辅助工具

3) **链表**相关的问题

4) **数组**相关的问题

5) **动态规划** DP（Dynamic Programming）

* 比较难，关键是要能想到状态转移方程

* [动态规划：从新手到专家](http://hawstein.com/posts/dp-novice-to-advanced.html)

6) **贪心**

7) **回溯**

* N皇后问题

8) **分治**

9) **二分/折半**

* 时间复杂度O(log N)