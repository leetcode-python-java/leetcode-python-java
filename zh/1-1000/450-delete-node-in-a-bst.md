# 450. 删除二叉搜索树中的节点 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解

> [**前往 is.bio 打造你的开发者个人IP →**](https://is.bio)

访问原文链接：[450. 删除二叉搜索树中的节点 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/450-delete-node-in-a-bst)，体验更佳！

力扣链接：[450. 删除二叉搜索树中的节点](https://leetcode.cn/problems/delete-node-in-a-bst), 难度等级：**中等**。

## LeetCode “450. 删除二叉搜索树中的节点”问题描述

给定一个二叉搜索树的根节点 **root** 和一个值 **key**，删除二叉搜索树中的 **key** 对应的节点，并保证二叉搜索树的性质不变。返回二叉搜索树（有可能被更新）的根节点的引用。

一般来说，删除节点可分为两个步骤：

1. 首先找到需要删除的节点；
2. 如果找到了，删除它。

**进阶：** 要求算法时间复杂度为 `O(h)`，h 为树的高度。

### [示例 1]

![](../../images/examples/450_1.jpg)

**输入**: `root = [5,3,6,2,4,null,7], key = 3`

**输出**: `[5,4,6,2,null,null,7]`

**解释**: 

<p>给定需要删除的节点值是 3，所以我们首先找到 3 这个节点，然后删除它。<br>
一个正确的答案是 [5,4,6,2,null,null,7], 如下图所示。<br>
另一个正确答案是 [5,2,6,null,4,null,7]。</p>

<p><img src="https://raw.githubusercontent.com/leetcode-python-java/leetcode-python-java/main/images/examples/450_2.jpg" alt=""></p>


### [示例 2]

**输入**: `root = [5,3,6,2,4,null,7], key = 0`

**输出**: `[5,3,6,2,4,null,7]`

**解释**: `二叉树不包含值为 0 的节点`

### [示例 3]

**输入**: `root = [], key = 0`

**输出**: `[]`

### [约束]

- 节点数的范围 `[0, 10^4]`.
- `-10^5 <= Node.val <= 10^5`
- 节点值唯一
- `root` 是合法的二叉搜索树
- `-10^5 <= key <= 10^5`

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
    def deleteNode(self, root: Optional[TreeNode], key: int) -> Optional[TreeNode]:
        if root is None:
            return None

        if root.val == key:
            if root.right: # If root has right child, then use the right child to replace root.
                child = root.right
                # Keypoint. Move `root.left` to the leftest leaf of root.right
                while child.left:
                    child = child.left
                child.left = root.left
                return root.right
            else: # If root doesn't have right child, then use the left child to replace root.
                return root.left
        elif root.val > key:
            root.left = self.deleteNode(root.left, key)
        else:
            root.right = self.deleteNode(root.right, key)
        
        return root
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

## 思路 2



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
    def deleteNode(self, root: Optional[TreeNode], key: int) -> Optional[TreeNode]:
        dummy = TreeNode(-1) # key 1. Having a dummy is to deal with the condition of `root.val == key`.
        dummy.left = root
        node = root # `node` is one `val == key`.
        parent = (dummy, True) # True means `is left`.
        found = False

        while node and not found:
            if node.val == key:
                found = True
            elif node.val > key:
                parent = (node, True) # True means `is left`.
                node = node.left
            else:
                parent = (node, False) # False means `is right`.
                node = node.right
        
        if not found:
            return root

        child_node = node.right or node.left # Prefer using `node.right` to replace `node`.
        is_left = parent[1]
        if is_left:
            parent[0].left = child_node # replace
        else:
            parent[0].right = child_node # replace
    
        if node.right and node.left:
            # move `node.left` to the left of leftest child of `node.right`.
            while child_node.left:
                child_node = child_node.left
            child_node.left = node.left
        
        return dummy.left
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

访问原文链接：[450. 删除二叉搜索树中的节点 - LeetCode Python/Java/C++/JS/C#/Go/Ruby 题解](https://owner.dev/leetcode/450-delete-node-in-a-bst)，体验更佳！

GitHub 仓库: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

