# 700. 二叉搜索树中的搜索 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解

> [**前往 is.bio 打造你的开发者个人IP →**](https://is.bio)

访问原文链接：[700. 二叉搜索树中的搜索 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/700-search-in-a-binary-search-tree)，体验更佳！

力扣链接：[700. 二叉搜索树中的搜索](https://leetcode.cn/problems/search-in-a-binary-search-tree), 难度等级：**简单**。

## LeetCode “700. 二叉搜索树中的搜索”问题描述

给定二叉搜索树（BST）的根节点 `root` 和一个整数值 `val`。

你需要在 BST 中找到节点值等于 `val` 的节点。返回以该节点为根的子树。如果节点不存在，则返回 `null` 。

### [示例 1]

![](../../images/examples/700_1.jpg)

**输入**: `root = [4,2,7,1,3], val = 2`

**输出**: `[2,1,3]`

### [示例 2]

![](../../images/examples/700_2.jpg)

**输入**: `root = [4,2,7,1,3], val = 5`

**输出**: `[]`

### [约束]

- 树中节点数在 `[1, 5000]` 范围内
- `1 <= Node.val <= 10^7`
- `root` 是二叉搜索树
- `1 <= val <= 10^7`

## 思路 1



## 复杂度

> `h` 是树的高度。如果树是平衡的，时间复杂度就降为 `O(log n)`.

- 时间复杂度: `O(h)`.
- 空间复杂度: `O(h)`.

## Python

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right


class Solution:
    def searchBST(self, root: TreeNode | None, val: int) -> TreeNode | None:
        if root is None or root.val == val:
            return root

        if val < root.val:
            return self.searchBST(root.left, val)
        else:        
            return self.searchBST(root.right, val)
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

## 思路 2



## 复杂度

- 时间复杂度: `O(log n)`.
- 空间复杂度: `O(log n)`.

## Python

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right


class Solution:
    def searchBST(self, root: TreeNode | None, val: int) -> TreeNode | None:
        self.val = val
        self.result = None
        self.dfs(root)
        return self.result

    def dfs(self, node):
        if self.result or node is None:
            return
        
        if node.val == self.val:
            self.result = node
        elif node.val > self.val:
            self.dfs(node.left)
        else:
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

访问原文链接：[700. 二叉搜索树中的搜索 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/700-search-in-a-binary-search-tree)，体验更佳！

GitHub 仓库: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

