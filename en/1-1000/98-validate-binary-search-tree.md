# 98. Validate Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

> [**Build Your Programmer Brand at is.bio →**](https://is.bio)

Visit original link: [98. Validate Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/98-validate-binary-search-tree) for a better experience!

LeetCode link: [98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree), difficulty: **Medium**.

## LeetCode description of "98. Validate Binary Search Tree"

Given the `root` of a binary tree, *determine if it is a valid binary search tree (BST)*.

A **valid BST** is defined as follows:

- The left subtree of a node contains only nodes with keys **strictly less than** the node's key.
- The right subtree of a node contains only nodes with keys **strictly greater than** the node's key.
- Both the left and right subtrees must also be binary search trees.

### [Example 1]

![](../../images/examples/98_1.jpg)

**Input**: `root = [2,1,3]`

**Output**: `true`

### [Example 2]

![](../../images/examples/98_2.jpg)

**Input**: `root = [5,1,4,null,null,3,6]`

**Output**: `false`

**Explanation**: 

<p>The root node&#39;s value is 5 but its right child&#39;s value is 4.</p>


### [Constraints]

- The number of nodes in the tree is in the range `[1, 10^4]`.
- `-2^31 <= Node.val <= 2^31 - 1`

## Intuition

For a binary search tree, what if we traverse the tree inorder?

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

Visit original link: [98. Validate Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/98-validate-binary-search-tree) for a better experience!

GitHub repository: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

