# 235. 二叉搜索树的最近公共祖先 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解

> [**前往 is.bio 打造你的开发者个人IP →**](https://is.bio)

访问原文链接：[235. 二叉搜索树的最近公共祖先 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/235-lowest-common-ancestor-of-a-binary-search-tree)，体验更佳！

力扣链接：[235. 二叉搜索树的最近公共祖先](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-search-tree), 难度等级：**中等**。

## LeetCode “235. 二叉搜索树的最近公共祖先”问题描述

给定一个二叉搜索树, 找到该树中两个指定节点的最近公共祖先。

[百度百科](https://baike.baidu.com/item/%E6%9C%80%E8%BF%91%E5%85%AC%E5%85%B1%E7%A5%96%E5%85%88/8918834?fr=aladdin)中最近公共祖先的定义为："对于有根树 T 的两个结点 p、q，最近公共祖先表示为一个结点 x，满足 x 是 p、q 的祖先且 x 的深度尽可能大（**一个节点也可以是它自己的祖先**）。"

### [示例 1]

![](../../images/examples/235_1.png)

**输入**: `root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8`

**输出**: `6`

**解释**: `节点 2 和节点 8 的最近公共祖先是 6 。`

### [示例 2]

![](../../images/examples/235_2.png)

**输入**: `root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 4`

**输出**: `2`

**解释**: 

<p>节点 2 和节点 4 的最近公共祖先是 2, 因为根据定义最近公共祖先节点可以为节点本身。</p>


### [示例 3]

**输入**: `root = [2,1], p = 2, q = 1`

**输出**: `2`

### [约束]

- 树中节点数目在范围 `[2, 10^5]` 内。
- `-10^9 <= Node.val <= 10^9`
- 所有 `Node.val` 互不相同 。
- `p != q`
- `p` 和 `q` 均存在于给定的二叉搜索树中。

## 思路



## 复杂度

> `h` 是树的高度。如果树是平衡的，时间复杂度就降为 `O(log n)`.

- 时间复杂度: `O(h)`.
- 空间复杂度: `O(h)`.

## Python

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, x):
#         self.val = x
#         self.left = None
#         self.right = None

class Solution:
    def lowestCommonAncestor(self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode') -> 'TreeNode':
        if root in (p, q):
            return root

        if root.val > max(p.val, q.val):
            return self.lowestCommonAncestor(root.left, p, q)
        elif root.val < min(p.val, q.val):
            return self.lowestCommonAncestor(root.right, p, q)
        else:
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

访问原文链接：[235. 二叉搜索树的最近公共祖先 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/235-lowest-common-ancestor-of-a-binary-search-tree)，体验更佳！

GitHub 仓库: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

