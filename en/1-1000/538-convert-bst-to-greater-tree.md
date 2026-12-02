# 538. Convert BST to Greater Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

> [**Build Your Programmer Brand at is.bio →**](https://is.bio)

Visit original link: [538. Convert BST to Greater Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/538-convert-bst-to-greater-tree) for a better experience!

LeetCode link: [538. Convert BST to Greater Tree](https://leetcode.com/problems/convert-bst-to-greater-tree), difficulty: **Medium**.

## LeetCode description of "538. Convert BST to Greater Tree"

Given the `root` of a Binary Search Tree (BST), convert it to a Greater Tree such that every key of the original BST is changed to the original key plus the sum of all keys greater than the original key in BST.

As a reminder, a *binary search tree* is a tree that satisfies these constraints:

- The left subtree of a node contains only nodes with keys **less than** the node's key.
- The right subtree of a node contains only nodes with keys **greater than** the node's key.
- Both the left and right subtrees must also be binary search trees.

**Note:** This question is the same as 1038: [https://leetcode.com/problems/binary-search-tree-to-greater-sum-tree/](https://leetcode.com/problems/binary-search-tree-to-greater-sum-tree/)

### [Example 1]

![](../../images/examples/538_1.png)

**Input**: `root = [4,1,6,0,2,5,7,null,null,null,3,null,null,null,8]`

**Output**: `[30,36,21,36,35,26,15,null,null,null,33,null,null,null,8]`

### [Example 2]

**Input**: `root = [0,null,1]`

**Output**: `[1,null,1]`

### [Constraints]

- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-10^4 <= Node.val <= 10^4`
- All the values in the tree are **unique**.
- `root` is guaranteed to be a valid binary search tree.

## Intuition

You can traverse a binary tree in any order you want, not limited to just the three: preorder, inorder, and postorder!

## Complexity

- Time complexity: `O(n)`.
- Space complexity: `O(n)`.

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

Visit original link: [538. Convert BST to Greater Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/538-convert-bst-to-greater-tree) for a better experience!

GitHub repository: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

