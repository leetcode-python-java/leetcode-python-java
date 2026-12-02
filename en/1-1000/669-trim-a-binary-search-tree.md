# 669. Trim a Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

> [**Build Your Programmer Brand at is.bio →**](https://is.bio)

Visit original link: [669. Trim a Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/669-trim-a-binary-search-tree) for a better experience!

LeetCode link: [669. Trim a Binary Search Tree](https://leetcode.com/problems/trim-a-binary-search-tree), difficulty: **Medium**.

## LeetCode description of "669. Trim a Binary Search Tree"

Given the `root` of a binary search tree and the lowest and highest boundaries as `low` and `high`, trim the tree so that all its elements lies in `[low, high]`. Trimming the tree should **not** change the relative structure of the elements that will remain in the tree (i.e., any node's descendant should remain a descendant). It can be proven that there is a **unique answer**.

Return *the root of the trimmed binary search tree*. Note that the root may change depending on the given bounds.

### [Example 1]

![](../../images/examples/669_1.jpg)

**Input**: `root = [1,0,2], low = 1, high = 2`

**Output**: `[1,null,2]`

### [Example 2]

![](../../images/examples/669_2.jpg)

**Input**: `root = [3,0,4,null,2,null,null,1], low = 1, high = 3`

**Output**: `[3,2,null,1]`

### [Constraints]

- The number of nodes in the tree is in the range `[1, 10^4]`.
- `0 <= Node.val <= 10^4`
- The value of each node in the tree is **unique**.
- `root` is guaranteed to be a valid binary search tree.
- `0 <= low <= high <= 10^4`

## Intuition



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
    def trimBST(self, root: TreeNode | None, low: int, high: int) -> TreeNode | None:
        if root is None:
            return None
        
        if root.val > high:
            return self.trimBST(root.left, low, high)
        
        if root.val < low:
            return self.trimBST(root.right, low, high)
        
        root.left = self.trimBST(root.left, low, high)
        root.right = self.trimBST(root.right, low, high)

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

Visit original link: [669. Trim a Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/669-trim-a-binary-search-tree) for a better experience!

GitHub repository: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

