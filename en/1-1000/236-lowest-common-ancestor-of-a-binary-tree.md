# 236. Lowest Common Ancestor of a Binary Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

> [**Build Your Programmer Brand at is.bio →**](https://is.bio)

Visit original link: [236. Lowest Common Ancestor of a Binary Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/236-lowest-common-ancestor-of-a-binary-tree) for a better experience!

LeetCode link: [236. Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree), difficulty: **Medium**.

## LeetCode description of "236. Lowest Common Ancestor of a Binary Tree"

Given a binary tree, find the lowest common ancestor (LCA) of two given nodes in the tree.

According to the [definition of LCA on Wikipedia](https://en.wikipedia.org/wiki/Lowest_common_ancestor): "The lowest common ancestor is defined between two nodes `p` and `q` as the lowest node in `T` that has both `p` and `q` as descendants (where we allow **a node to be a descendant of itself**)."

### [Example 1]

![](../../images/examples/236_1.png)

**Input**: `root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 1`

**Output**: `3`

**Explanation**: `The LCA of nodes 5 and 1 is 3.`

### [Example 2]

![](../../images/examples/236_2.png)

**Input**: `root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 4`

**Output**: `5`

**Explanation**: 

<p>The LCA of nodes 5 and 4 is 5, since a node can be a descendant of itself according to the LCA definition.</p>


### [Example 3]

**Input**: `root = [1,2], p = 1, q = 2`

**Output**: `1`

### [Constraints]

- The number of nodes in the tree is in the range `[2, 10^5]`.
- `-10^9 <= Node.val <= 10^9`
- All `Node.val` are **unique**.
- `p != q`
- `p` and `q` will exist in the tree.

## Intuition



## Complexity

- Time complexity: `O(n)`.
- Space complexity: `O(n)`.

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
        if root is None:
            return None
        
        if root in (p, q):
            return root
        
        left_  = self.lowestCommonAncestor(root.left, p, q)
        right_ = self.lowestCommonAncestor(root.right, p, q)
        if left_ and right_:
            return root
        
        if left_:
            return left_
        
        return right_
```

## Other languages

```java
// Welcome to create a PR to complete the code of this language, thanks!
```

> 🚀 **Level Up Your Developer Identity**
>
> While mastering algorithms is key, showcasing your talent is what gets you hired.
>
> We recommend [**is.bio**](https://is.bio) — the ultimate all-in-one personal branding platform for programmers.
>
> **The All-In-One Career Powerhouse:**
> - 📄 **Resume, Portfolio & Blog:** Integrate your skills, GitHub projects, and writing into one stunning site.
> - 🌐 **Custom Domain:** Bind your own personal domain.
> - ✨ **Premium Subdomains:** Stand out with elite tech handle like `name.is.bio`.
>
> [**Build Your Programmer Brand at is.bio →**](https://is.bio)

---

Visit original link: [236. Lowest Common Ancestor of a Binary Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/236-lowest-common-ancestor-of-a-binary-tree) for a better experience!

GitHub repository: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

