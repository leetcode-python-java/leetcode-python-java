# 617. 合并二叉树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解

> [**前往 is.bio 打造你的开发者个人IP →**](https://is.bio)

访问原文链接：[617. 合并二叉树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/617-merge-two-binary-trees)，体验更佳！

力扣链接：[617. 合并二叉树](https://leetcode.cn/problems/merge-two-binary-trees), 难度等级：**简单**。

## LeetCode “617. 合并二叉树”问题描述

给你两棵二叉树： `root1` 和 `root2` 。

想象一下，当你将其中一棵覆盖到另一棵之上时，两棵树上的一些节点将会重叠（而另一些不会）。你需要将这两棵树合并成一棵新二叉树。合并的规则是：如果两个节点重叠，那么将这两个节点的值相加作为合并后节点的新值；否则，**不为** null 的节点将直接作为新二叉树的节点。

返回合并后的二叉树。

**注意:** 合并过程必须从两个树的根节点开始。

### [示例 1]

![](../../images/examples/617_1.jpg)

**输入**: `root1 = [1,3,2,5], root2 = [2,1,3,null,4,null,7]`

**输出**: `[3,4,5,5,4,null,7]`

### [示例 2]

**输入**: `root1 = [1], root2 = [1,2]`

**输出**: `[2,2]`

### [约束]

- 两棵树中的节点数目在范围 `[0, 2000]` 内
- `-10^4 <= Node.val <= 10^4`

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
    def mergeTrees(self, root1: TreeNode | None, root2: TreeNode | None) -> TreeNode | None:
        if root1 is None:
            return root2
        
        if root2 is None:
            return root1
        
        root1.val += root2.val
        root1.left = self.mergeTrees(root1.left, root2.left)
        root1.right = self.mergeTrees(root1.right, root2.right)
        return root1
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

访问原文链接：[617. 合并二叉树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/617-merge-two-binary-trees)，体验更佳！

GitHub 仓库: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

