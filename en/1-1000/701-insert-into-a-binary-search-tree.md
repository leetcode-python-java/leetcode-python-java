# 701. Insert into a Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions

> [**Build Your Programmer Brand at is.bio →**](https://is.bio)

Visit original link: [701. Insert into a Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/701-insert-into-a-binary-search-tree) for a better experience!

LeetCode link: [701. Insert into a Binary Search Tree](https://leetcode.com/problems/insert-into-a-binary-search-tree), difficulty: **Medium**.

## LeetCode description of "701. Insert into a Binary Search Tree"

You are given the `root` node of a binary search tree (BST) and a `value` to insert into the tree. Return *the root node of the BST after the insertion*. It is **guaranteed** that the new value does not exist in the original BST.

**Notice** that there may exist multiple valid ways for the insertion, as long as the tree remains a BST after insertion. You can return **any of them**.

### [Example 1]

![](../../images/examples/701_1.jpg)

**Input**: `root = [4,2,7,1,3], val = 5`

**Output**: `[4,2,7,1,3,5]`

**Explanation**: 

<p>Another accepted tree is:</p>

<p><img src="https://raw.githubusercontent.com/leetcode-python-java/leetcode-python-java/main/images/examples/701_2.jpg" alt=""></p>


### [Example 2]

**Input**: `root = [40,20,60,10,30,50,70], val = 25`

**Output**: `[40,20,60,10,30,50,70,null,null,25]`

### [Example 3]

**Input**: `root = [4,2,7,1,3,null,null,null,null,null,null], val = 5`

**Output**: `[4,2,7,1,3,5]`

### [Constraints]

- The number of nodes in the tree will be in the range `[0, 10^4]`.
- `-10^8 <= Node.val <= 10^8`
- All the values `Node.val` are **unique**.
- `-10^8 <= val <= 10^8`
- It's **guaranteed** that `val` does not exist in the original BST.

## Intuition



## Complexity

> `h` is the height of the tree. If the tree is balanced, the time complexity would be reduced to `O(log n)`.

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

Visit original link: [701. Insert into a Binary Search Tree - LeetCode Python/Java/C++/JS/C#/Go/Ruby Solutions](https://owner.dev/leetcode/701-insert-into-a-binary-search-tree) for a better experience!

GitHub repository: [leetcode-python-java](https://github.com/leetcode-python-java/leetcode-python-java).

