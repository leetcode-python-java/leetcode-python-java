# 106. Construct Binary Tree from Inorder and Postorder Traversal - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

> [**Build Your Programmer Brand at is.bio →**](https://is.bio)

Visit original link: [106. Construct Binary Tree from Inorder and Postorder Traversal - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/106-construct-binary-tree-from-inorder-and-postorder-traversal) for a better experience!

LeetCode link: [106. Construct Binary Tree from Inorder and Postorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal), difficulty: **Medium**.

## LeetCode description of "106. Construct Binary Tree from Inorder and Postorder Traversal"

Given two integer arrays `inorder` and `postorder` where `inorder` is the inorder traversal of a binary tree and `postorder` is the postorder traversal of the same tree, construct and return *the binary tree*.

### [Example 1]

![](../../images/examples/106_1.jpg)

**Input**: `inorder = [9,3,15,20,7], postorder = [9,15,7,20,3]`

**Output**: `[3,9,20,null,null,15,7]`

### [Example 2]

**Input**: `inorder = [-1], postorder = [-1]`

**Output**: `[-1]`

### [Constraints]

- `1 <= inorder.length <= 3000`
- `postorder.length == inorder.length`
- `-3000 <= inorder[i], postorder[i] <= 3000`
- `inorder` and `postorder` consist of **unique** values.
- Each value of `postorder` also appears in `inorder`.
- `inorder` is **guaranteed** to be the inorder traversal of the tree.
- `postorder` is **guaranteed** to be the postorder traversal of the tree.

## Intuition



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
    def buildTree(self, inorder: list[int], postorder: list[int]) -> TreeNode | None:
        if not postorder:
            return
        
        root_val = postorder[-1] # The last one is the root
        root_index = inorder.index(root_val)
        root = TreeNode(root_val)
        root.left = self.buildTree(
            inorder[:root_index],
            postorder[:root_index]
        ) # The left side of both inorder and postorder is the left tree
        root.right = self.buildTree(
            inorder[root_index + 1:],
            postorder[root_index:len(postorder) - 1]
        )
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

Visit original link: [106. Construct Binary Tree from Inorder and Postorder Traversal - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/106-construct-binary-tree-from-inorder-and-postorder-traversal) for a better experience!

GitHub repository: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

