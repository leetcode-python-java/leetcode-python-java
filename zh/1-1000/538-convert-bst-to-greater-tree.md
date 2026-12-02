# 538. 把二叉搜索树转换为累加树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解

> [**前往 is.bio 打造你的开发者个人IP →**](https://is.bio)

访问原文链接：[538. 把二叉搜索树转换为累加树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/538-convert-bst-to-greater-tree)，体验更佳！

力扣链接：[538. 把二叉搜索树转换为累加树](https://leetcode.cn/problems/convert-bst-to-greater-tree), 难度等级：**中等**。

## LeetCode “538. 把二叉搜索树转换为累加树”问题描述

给出二叉 **搜索** 树的根节点 `root`，该树的节点值各不相同，请你将其转换为累加树（Greater Sum Tree），将其转换为一个更大的树，使得原始二叉搜索树中的每个节点值都变为原本值加上原本二叉搜索树中所有比该节点值大的节点值的总和。

提醒一下，二叉搜索树满足下列约束条件：

- 节点的左子树仅包含键 **小于** 节点键的节点。
- 节点的右子树仅包含键 **大于** 节点键的节点。
- 左右子树也必须是二叉搜索树。

**注意:** 本题和 1038: [https://leetcode.cn/problems/binary-search-tree-to-greater-sum-tree/](https://leetcode.cn/problems/binary-search-tree-to-greater-sum-tree/) 相同

### [示例 1]

![](../../images/examples/538_1.png)

**输入**: `root = [4,1,6,0,2,5,7,null,null,null,3,null,null,null,8]`

**输出**: `[30,36,21,36,35,26,15,null,null,null,33,null,null,null,8]`

### [示例 2]

**输入**: `root = [0,null,1]`

**输出**: `[1,null,1]`

### [约束]

- 树中的节点数介于 `0` 和 `10^4` 之间。
- 每个节点的值介于 `-10^4` 和 `10^4` 之间。
- 树中的所有值 **互不相同** 。
- 给定的树为二叉搜索树。

## 思路

你可以以任何想要的顺序遍历一个二叉树，而不局限于 preorder, inorder, postorder 这三种！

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
    def convertBST(self, root: Optional[TreeNode]) -> Optional[TreeNode]:
        self.increment = 0
        self.traverse(root)
        return root

    def traverse(self, node):
        if node is None:
            return None
        
        self.traverse(node.right)

        node.val += self.increment
        self.increment = node.val
        
        self.traverse(node.left)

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

访问原文链接：[538. 把二叉搜索树转换为累加树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/538-convert-bst-to-greater-tree)，体验更佳！

GitHub 仓库: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

