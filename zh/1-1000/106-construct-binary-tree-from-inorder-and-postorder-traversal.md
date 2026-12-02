# 106. 从中序与后序遍历序列构造二叉树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解

> [**前往 is.bio 打造你的开发者个人IP →**](https://is.bio)

访问原文链接：[106. 从中序与后序遍历序列构造二叉树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/106-construct-binary-tree-from-inorder-and-postorder-traversal)，体验更佳！

力扣链接：[106. 从中序与后序遍历序列构造二叉树](https://leetcode.cn/problems/construct-binary-tree-from-inorder-and-postorder-traversal), 难度等级：**中等**。

## LeetCode “106. 从中序与后序遍历序列构造二叉树”问题描述

给定两个整数数组 `inorder` 和 `postorder` ，其中 `inorder` 是二叉树的中序遍历， `postorder` 是同一棵树的后序遍历，请你构造并返回这颗 *二叉树* 。

### [示例 1]

![](../../images/examples/106_1.jpg)

**输入**: `inorder = [9,3,15,20,7], postorder = [9,15,7,20,3]`

**输出**: `[3,9,20,null,null,15,7]`

### [示例 2]

**输入**: `inorder = [-1], postorder = [-1]`

**输出**: `[-1]`

### [约束]

- `1 <= inorder.length <= 3000`
- `postorder.length == inorder.length`
- `-3000 <= inorder[i], postorder[i] <= 3000`
- `inorder` 和 `postorder` 都由 **不同** 的值组成
- `postorder` 中每一个值都在 `inorder` 中
- `inorder` **保证**是树的中序遍历
- `postorder` **保证**是树的后序遍历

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
    def buildTree(self, inorder: list[int], postorder: list[int]) -> TreeNode | None:
        if not postorder:
            return
        
        root_val = postorder[-1] # The last one is the root
        root_index = inorder.index(root_val)
        root = TreeNode(root_val)
        root.left = self.buildTree(
            inorder[:root_index],
            postorder[:root_index]
        ) # The left side of both inorder and postorder is the left tree
        root.right = self.buildTree(
            inorder[root_index + 1:],
            postorder[root_index:len(postorder) - 1]
        )
        return root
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

访问原文链接：[106. 从中序与后序遍历序列构造二叉树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/106-construct-binary-tree-from-inorder-and-postorder-traversal)，体验更佳！

GitHub 仓库: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

