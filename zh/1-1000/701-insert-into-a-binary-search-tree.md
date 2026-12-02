# 701. 二叉搜索树中的插入操作 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解

> [**前往 is.bio 打造你的开发者个人IP →**](https://is.bio)

访问原文链接：[701. 二叉搜索树中的插入操作 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/701-insert-into-a-binary-search-tree)，体验更佳！

力扣链接：[701. 二叉搜索树中的插入操作](https://leetcode.cn/problems/insert-into-a-binary-search-tree), 难度等级：**中等**。

## LeetCode “701. 二叉搜索树中的插入操作”问题描述

给定二叉搜索树（BST）的根节点 `root` 和要插入树中的值 `value` ，将值插入二叉搜索树。 返回插入后二叉搜索树的根节点。 输入数据 **保证** ，新值和原始二叉搜索树中的任意节点值都不同。

**注意**，可能存在多种有效的插入方式，只要树在插入后仍保持为二叉搜索树即可。 你可以返回 **任意有效的结果** 。

### [示例 1]

![](../../images/examples/701_1.jpg)

**输入**: `root = [4,2,7,1,3], val = 5`

**输出**: `[4,2,7,1,3,5]`

**解释**: 

<p>另一个满足题目要求可以通过的树是：</p>

<p><img src="https://raw.githubusercontent.com/leetcode-python-java/leetcode-python-java/main/images/examples/701_2.jpg" alt=""></p>


### [示例 2]

**输入**: `root = [40,20,60,10,30,50,70], val = 25`

**输出**: `[40,20,60,10,30,50,70,null,null,25]`

### [示例 3]

**输入**: `root = [4,2,7,1,3,null,null,null,null,null,null], val = 5`

**输出**: `[4,2,7,1,3,5]`

### [约束]

- 树中的节点数将在 `[0, 10^4]` 的范围内。
- `-10^8 <= Node.val <= 10^8`
- 所有值 `Node.val` 是 **独一无二** 的。
- `-10^8 <= val <= 10^8`
- **保证** `val` 在原始BST中不存在。

## 思路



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
    def insertIntoBST(self, root: TreeNode | None, val: int) -> TreeNode | None:
        if root is None:
            return TreeNode(val)

        if val > root.val:
            root.right = self.insertIntoBST(root.right, val)
        else:
            root.left = self.insertIntoBST(root.left, val)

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

访问原文链接：[701. 二叉搜索树中的插入操作 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/701-insert-into-a-binary-search-tree)，体验更佳！

GitHub 仓库: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

