## Sliding Window
### Application scenario: repeating string

With help of a hashtable (store index), a start pointer (staring index of current window) and an iterator. 

Remember to update start pointer and it is only allowed to move right.

## Sort
### Application scenario: everywhere

MergeSort: recursively slice the list into two part and merge them. O(n * log(n))

QuickSort: recursively move all elements less than pivot to the left and all elements greater than pivot to the right (partition). Finally, find the right place for the pivot. 

--> QuickSelect (find an element on the right rank, partially sorted).

* in-place modification:
***

`def partition(nums):`

    pivot = nums[-1]

    idx = 0  # processed index

    for i in range(len(nums)-1):

        if nums[i] < pivot:

            nums[idx], nums[i] = nums[i], nums[idx]

    nums[-1], nums[idx] = nums[idx], nums[-1]

* swap (also can store the pivot and replace index):
***

`def partition(nums):`

    pivot = nums[-1]

    i, j = 0, len(nums)-1

    while i < j:

        while nums[i] <= pivot and i < j:  # stop when greater than pivot

            i += 1

        nums[i], nums[j] = nums[j], nums[i]

        while nums[j] >= pivot and i < j:  # stop when less than pivot

            j -= 1

        nums[i], nums[j] = nums[j], nums[i]

* three-way partition; Dutch national flag problem
***

`def threePartition(nums):`

    pivot = nums[-1]

    idx, idx1, idx2 = 0, 0, len(nums)-1  # idx is end of < pivot, idx1 is end of pivot, idx2 is start of > pivot

    while idx1 <= idx2:

        if nums[idx1] < pivot:

            nums[idx], nums[idx1] = nums[idx1], nums[idx]

            idx += 1

            idx1 += 1

        elif nums[idx1] > pivot:

            nums[idx1], nums[idx2] = nums[idx2], nums[idx1]

            idx2 -= 1

        else:  # == pivot

            idx1 += 1

## Knuth-Morris-Pratt algorithm (KMP)
### Application scenario: substring search, string compare

Analyze the given pattern first, figure out which index jump to if the next character fails to match.

***

`def createPI(p):`

    length = len(p)

    pi = [0] * length  # next index to jump if next character fails to match; Actually the last index is useless

    pi[0] = -1  # first one has no prefix

    idx = -1  # Assume characters before this pointer (inclusive) match

    for i in range(1, length):

        while idx != -1 and p[idx+1] != p[i]:  # stop when idx == -1 or the next character match

            idx = p[idx]

        if p[i] == p[idx+1]:

            idx += 1

        pi[i] = idx

    return pi

`def KMP(s, p):`

    pi = createPI(p)

    idx = -1  # before this pointer, matched

    for i in range(len(s)):

        while idx != -1 and p[idx+1] != s[i]:  # stop when idx == -1 or the next character match

            idx = pi[idx]

        if p[idx+1] == s[i]:

            idx += 1

        if idx == len(p)-1:

            return True

    return False

## Next Permutation Pattern
### Application scenario: permutation related

Next permutation means no more possible sequence under this leading number. Here, I define the leading number as the farthest number which is less than its right neighbor. 

If there is no such a leading number, then the whole sequence is within descending order, which leads to reverse the whole sequence. 

After finding the leading number, swap it with a just greater number after it. Notice that the sequence after the leading number is descending and swapping doesn't affect the order.

Finally, we reverse the afterward sequence. We will make the sequence after the leading number ascending.

## Stack
### Application scenario: parenthese, DFS

## Tree Traversal
### Application scenario: tree

* pre-order traversal
***

`def recursivePre(root):`

    if not root:

        return

    # output root here

    recursivePre(root.left)

    recursivePre(root.right)

`def iterativePre(root):`

    if not root:

        return

    queue = []

    addLeft(root, queue)

    while queue:

        node = queue.pop(0)

        addLeft(node.right)

`def addLeft(root, queue):`

    while root:

        # output root here

        queue.append(root)

        root = root.left

* in-order traversal
***

`def recursiveIn(root):`

    if not root:

        return

    recursiveIn(root.left)

    # output root here

    recursiveIn(root.right)

`def iterativeIn(root):`

    if not root:

        return

    queue = []

    addLeft(root, queue)

    while queue:

        node = queue.pop(0)
        
        # output node here

        addLeft(node.right)

`def addLeft(root, queue):`

    while root:

        queue.append(root)

        root = root.left


* post-order traversal
***

`def recursivePost(root):`

    if not root:

        return

    recursivePost(root.left)

    recursivePost(root.right)

    # output root here

`def iterativePost(root):  # could also use a stack and visited marks`

    if not root:

        return

    prev = None  # last poped node

    stack = []

    addLeft(root, stack)

    while stack:

        top = stack[-1]

        if prev == top.right or not top.right:  # pop only when right child finished

            prev = stack.pop()

            # output prev here

        else:

            addLeft(top.right, stack)

`def addLeft(root, stack):`

    while root:

        stack.append(root)

        root = root.left

* level-order traversal
***

`def levelOrder(root):`  # also could use two queues

    if not root:

        return 

    queue = [(root, 0)]

    prev = 1

    while queue:

        node, level = queue.pop(0)

        # check if the level is the same as prev, if not create a new row and change prev; output node here

        if node.left:

            queue.append((node.left, 1-level))

        if node.right:

            queue.append((node.right, 1-level))

* Morris traversal
***

Morris traversal can do tree traversal without recursion and extra space. It is based on the idea of a threaded binary tree.

Take in-order traversal for example. Start with root.
1. if the current node has no left child:
    * move to its right child
2. if the current node has left child:
    * make the current to be the right child of the rightmost node of its left subtree, move to its left
    * or we already cover this node, we will set the right child of the rightmost node of its left subtree to be None and move to it right

See code: https://www.geeksforgeeks.org/inorder-tree-traversal-without-recursion-and-without-stack/