# 235. Lowest Common Ancestor of a Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

> [**Build Your Programmer Brand at is.bio →**](https://is.bio)

Visit original link: [235. Lowest Common Ancestor of a Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/235-lowest-common-ancestor-of-a-binary-search-tree) for a better experience!

LeetCode link: [235. Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree), difficulty: **Medium**.

## LeetCode description of "235. Lowest Common Ancestor of a Binary Search Tree"

Given a binary search tree (BST), find the lowest common ancestor (LCA) node of two given nodes in the BST.

According to the [definition of LCA on Wikipedia](https://en.wikipedia.org/wiki/Lowest_common_ancestor): "The lowest common ancestor is defined between two nodes `p` and `q` as the lowest node in `T` that has both `p` and `q` as descendants (where we allow **a node to be a descendant of itself**)."

### [Example 1]

![](../../images/examples/235_1.png)

**Input**: `root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8`

**Output**: `6`

**Explanation**: `The LCA of nodes 2 and 8 is 6.`

### [Example 2]

![](../../images/examples/235_2.png)

**Input**: `root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 4`

**Output**: `2`

**Explanation**: 

<p>The LCA of nodes 2 and 4 is 2, since a node can be a descendant of itself according to the LCA definition.</p>


### [Example 3]

**Input**: `root = [2,1], p = 2, q = 1`

**Output**: `2`

### [Constraints]

- The number of nodes in the tree is in the range `[2, 10^5]`.
- `-10^9 <= Node.val <= 10^9`
- All `Node.val` are **unique**.
- `p != q`
- `p` and `q` will exist in the BST.

## Intuition



## Complexity

> `h` is the height of the tree. If the tree is balanced, the time complexity drops to `O(log n)`.

- Time complexity: `O(h)`.
- Space complexity: `O(h)`.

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

Visit original link: [235. Lowest Common Ancestor of a Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/235-lowest-common-ancestor-of-a-binary-search-tree) for a better experience!

GitHub repository: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

