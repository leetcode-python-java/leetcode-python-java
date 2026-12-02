# 98. 验证二叉搜索树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解

> [**前往 is.bio 打造你的开发者个人IP →**](https://is.bio)

访问原文链接：[98. 验证二叉搜索树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/98-validate-binary-search-tree)，体验更佳！

力扣链接：[98. 验证二叉搜索树](https://leetcode.cn/problems/validate-binary-search-tree), 难度等级：**中等**。

## LeetCode “98. 验证二叉搜索树”问题描述

给你一个二叉树的根节点 `root` ，判断其是否是一个有效的二叉搜索树。

**有效** 二叉搜索树定义如下：

- 节点的左子树只包含 **严格小于** 当前节点的数。
- 节点的右子树只包含 **严格大于** 当前节点的数。
- 所有左子树和右子树自身必须也是二叉搜索树。

### [示例 1]

![](../../images/examples/98_1.jpg)

**输入**: `root = [2,1,3]`

**输出**: `true`

### [示例 2]

![](../../images/examples/98_2.jpg)

**输入**: `root = [5,1,4,null,null,3,6]`

**输出**: `false`

**解释**: `根节点的值是 5 ，但是右子节点的值是 4 。`

### [约束]

- 树中节点数目范围在 `[1, 10^4]` 内
- `-2^31 <= Node.val <= 2^31 - 1`

## 思路

对于一个二叉搜索树，如果我们中序遍历它，会有什么发现？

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
    def isValidBST(self, root: TreeNode | None) -> bool:
        # For a binary search tree, what if we traverse the tree inorder?
        self.is_valid = True
        self.pre_val = None
        self.dfs(root)
        return self.is_valid
    
    def dfs(self, node):
        if not self.is_valid:
            return
        if node is None:
            return

        self.dfs(node.left)
        
        if self.pre_val is not None and self.pre_val >= node.val:
            self.is_valid = False
            return

        self.pre_val = node.val

        self.dfs(node.right)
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

访问原文链接：[98. 验证二叉搜索树 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/98-validate-binary-search-tree)，体验更佳！

GitHub 仓库: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

