# 108. 将有序数组转换为二叉搜索树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解

> [**前往 is.bio 打造你的开发者个人IP →**](https://is.bio)

访问原文链接：[108. 将有序数组转换为二叉搜索树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/108-convert-sorted-array-to-binary-search-tree)，体验更佳！

力扣链接：[108. 将有序数组转换为二叉搜索树](https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree), 难度等级：**简单**。

## LeetCode “108. 将有序数组转换为二叉搜索树”问题描述

给你一个整数数组 `nums` ，其中元素已经按 **升序** 排列，请你将其转换为一棵 **平衡** 二叉搜索树。

### [示例 1]

![](../../images/examples/108_1.jpg)

**输入**: `nums = [-10,-3,0,5,9]`

**输出**: `[0,-3,9,-10,null,5]`

**解释**: 

<p>[0,-10,5,null,-3,null,9] 也将被视为正确答案：</p>

<p><img src="https://raw.githubusercontent.com/leetcode-python-java/leetcode-python-java/main/images/examples/108_3.jpg" alt=""></p>


### [示例 2]

![](../../images/examples/108_2.jpg)

**输入**: `nums = [1,3]`

**输出**: `[3,1]`

**解释**: `[1,null,3] 和 [3,1] 都是高度平衡二叉搜索树。`

### [约束]

- `1 <= nums.length <= 10^4`
- `-10^4 <= nums[i] <= 10^4`
- `nums` 按 **严格递增** 顺序排列

## 思路



## 复杂度

- 时间复杂度: `O(n)`.
- 空间复杂度: `O(n)`.

## Python

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right

class Solution:
    def sortedArrayToBST(self, nums: list[int]) -> TreeNode | None:
        if not nums:
            return None
        
        mid = len(nums) // 2
        node = TreeNode(nums[mid])
        node.left = self.sortedArrayToBST(nums[:mid])
        node.right = self.sortedArrayToBST(nums[mid + 1:])
        
        return node
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

> 🚀 **打造你的开发者个人IP**
>
> 掌握算法是成功的基石，而全方位展示你的才华则是获得垂青的关键。
>
> 我的另一个项目 [**is.bio**](https://is.bio) —— 专为程序员打造的“全能型”个人品牌展示平台。
>
> **三位一体（All-In-One）的职场利器：**
> - 📄 **简历 + 作品集 + 博客：** 将你的 GitHub 项目、技术心得与职场经历完美融合。
> - 🌐 **永久免费自定义域名：** 支持绑定你自己的独立域名，且该功能永久免费。
> - ✨ **顶级行业子域名：** 提供 `name.is.bio`，极具职业含金量的专属域名。

>
> [**立即前往 is.bio 打造你的个人品牌 →**](https://is.bio)

---

访问原文链接：[108. 将有序数组转换为二叉搜索树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/108-convert-sorted-array-to-binary-search-tree)，体验更佳！

GitHub 仓库: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

