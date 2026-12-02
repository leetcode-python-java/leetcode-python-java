# 700. Search in a Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

> [**Build Your Programmer Brand at is.bio →**](https://is.bio)

Visit original link: [700. Search in a Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/700-search-in-a-binary-search-tree) for a better experience!

LeetCode link: [700. Search in a Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree), difficulty: **Easy**.

## LeetCode description of "700. Search in a Binary Search Tree"

You are given the `root` of a binary search tree (BST) and an integer `val`.

Find the node in the BST that the node's value equals `val` and return the subtree rooted with that node. If such a node does not exist, return `null`.

### [Example 1]

![](../../images/examples/700_1.jpg)

**Input**: `root = [4,2,7,1,3], val = 2`

**Output**: `[2,1,3]`

### [Example 2]

![](../../images/examples/700_2.jpg)

**Input**: `root = [4,2,7,1,3], val = 5`

**Output**: `[]`

### [Constraints]

- The number of nodes in the tree is in the range `[1, 5000]`.
- `1 <= Node.val <= 10^7`
- `root` is a binary search tree.
- `1 <= val <= 10^7`

## Intuition 1



## Complexity

> `h` is the height of the tree. If the tree is balanced, the time complexity drops to `O(log n)`.

- Time complexity: `O(h)`.
- Space complexity: `O(h)`.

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

## Intuition 2



## Complexity

- Time complexity: `O(log n)`.
- Space complexity: `O(log n)`.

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

Visit original link: [700. Search in a Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/700-search-in-a-binary-search-tree) for a better experience!

GitHub repository: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

