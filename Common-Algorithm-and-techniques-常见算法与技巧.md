## Sliding Window
### Application scenario: repeating string

With help of a hashtable (store index), a start pointer (staring index of current window) and an iterator. 

Remember to update start pointer and it is only allowed to move right.

## Sort
### Application scenario: everywhere

MergeSort: recursively slice the list into two part and merge them. O(n * log(n))

RadixSort: place elements in different ordered buckets based on digits.

***
need HeapSort, every sort from GeeksforGeeks

`def radixSort(nums):`

    bucket = [[] for i in range(10)]  # intermediate bucket from 0 - 9

    maximum = max(nums)

    dev = 1

    while maximum // dev > 0:  # start from the last digit

        for e in nums:

            bucket[(e//dev)%10].append(e)

        nums = []

        for each in bucket:

            nums.extend(each)

        bucket = [[] for i in range(10)]

        dev *= 10

    return nums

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

            idx += 1
    nums[-1], nums[idx] = nums[idx], nums[-1]

* sum-up:
***
`def quickSort(self, nums, l, r):`

        if l >= r:  # empty

            return

        idx = self.partition(nums, pivot, l, r)  # idx is the index of pivot

        self.quickSort(nums, l, idx-1)

        self.quickSort(nums, idx+1, r)

        return
        
`def partition(self, nums, pivot, l, r):`  # assume only one pivot

        pivot = nums[r]

        idx = l

        for i in range(l, r):

            if nums[i] < pivot:  # move all < pivot to left

                nums[idx], nums[i] = nums[i], nums[idx]

                idx += 1

        nums[idx], nums[r] = nums[r], nums[idx]

        return idx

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

For example: x1x2...xi...xn is the pattern and xi is the char fails matching. Then we need to figure out x1...xj which is the subset of x1...xi and x1...xj should match with xk...xi-1 (k = i-2-j). It means if we fail at index i, we jump to j and check if index j+1 matches.

***

`def createPI(p):`

    length = len(p)

    pi = [0] * length  # next index to jump if next character fails to match; Actually the last index is useless

    pi[0] = -1  # first one has no prefix

    idx = -1  # Assume characters before this pointer (inclusive) match; similar trick from RemoveDuplicate and Partition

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

    stack = []

    addLeft(root, stack)

    while stack:

        node = stack.pop()

        addLeft(node.right, stack)

`def addLeft(root, stack):`

    while root:

        # output root here

        stack.append(root)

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

    stack = []

    addLeft(root, stack)

    while stack:

        node = stack.pop()
        
        # output node here

        addLeft(node.right, stack)

`def addLeft(root, stack):`

    while root:

        stack.append(root)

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

## Isomorphism string
### Application scenario: one each time switch, all switch in one time


想到的例子和和楼上类似，很困惑。请教大神们！！！
以楼上的例子为例：edabc -> dcbca. 我们有 e -> d -> c -> a -> b -> c 的环， 而且 s  <-> p 单射。
但是注意到 b 和 d 同时指向 c， 如果redirect b -> d, 仍然有环。此时存在路径, edabc -> edadc -> edbdc -> edbda -> ecbca -> dcbca。此作何解？

另外如果考虑顺序，每次从左到右。adce -> dadc 也可成立，并且符合楼主总结的情况。

因为从很多地方看到这题是解环，很怀疑是不是自己的例子有误或者哪里理解错了。十分困惑，请大神们解答一下！！！

结合楼主提到的证明和几个反例，我觉得contex2应该添加条件：如果有loop，但是loop中如果最大的degree > 2， 即函数不是s->p的bijection，仍然可以成立。因为我们永远可以用loop以为的这个点来solve loop（即所谓的extra char），并且不论这个点在不在其他loop里。
而对于可以选取其他字母的情况，看loop number和可用字母数是不充分的。因为如果有loop重叠的情况，我们可以用一个extra char去solve。所以loop number是一个不紧确的上界，不够充分。同样来自于证明，这种情况下只用看s->p是否injective就够了（当然要考虑range）。

定理1：如果A是B的真子集，那么s可以变换到p，当且仅当R是一个函数。

定理2：如果A与B相等，那么s可以变换到p，当且仅当R是一个函数并且其不是一个除恒等（identity）以外的双射函数。


## XOR
### Application scenario: single number

Given a non-empty array of integers, every element appears k times except for one. Find that single one.
For k == 2, apply XOR directly => a XOR 0 = a, a XOR a = 0. For k > 2, need more indicator.
Also, can use math to solve the single number problem. Take k == 2 for example, a = sum(set(list))*2 - sum(set(list)).

## Pointer
### Application scenario: linked list

* quick and slow pointers

use quick and slow pointers to detect cycle and cut the linked list.

* find middle item, reverse the list in O(n), find last N nodes
* find the start of the loop/cycle

## Cycle detection
### Application scenario: directed graph and undirected graph, tree

* Topological sort
* Union Find
* Dijkstra Algorithm with min-heap. Once an edge is poped out from the heap, it means this edge is already relaxed. Untill all edge relaxed.

code

## Trie
### Application scenario: prefix tree

GCD 铺格子证明，wikipedia动态演示 https://en.wikipedia.org/wiki/Euclidean_algorithm#/media/File:Euclidean_algorithm_1071_462.gif

Prefix Sum
https://www.geeksforgeeks.org/number-subarrays-m-odd-numbers/
https://www.geeksforgeeks.org/maximum-value-array-m-range-increment-operations/

Use two heap to find a median of a stream. If we know the length of the stream, then just need one heap.

指针知道能解释多少的内存；如果拿子类指针指向父类对象，会导致解释其他内存空间的情况。

单调栈，单调队列

Binary search final stage: high | low, then check which range valid

DFS find SCC of DAG (strong connected component) in linear time

Can use zip(*matrix) to get col of matrix

iterator, generator and yield

## BackTracking
### Application scenario: test and find all possibility

* Example: combination sum
***
`def combinationSum(self, candidates: List[int], target: int) -> List[List[int]]:`

        def dfs(start, target, path):

            if target == 0:  # base case

                res.append(path[:])  # copy list

                return

            for i in range(start, n):  # start with each candidates for each target

                curr = candidates[i]

                if target < curr:  # already smaller, not valid afterwards

                    break

                path.append(curr)

                dfs(i, target-curr, path)  # or use copy constructor: dfs(i, target, path+[curr])

                path.pop()  # compensate
            
        res = []

        candidates.sort()

        n = len(candidates)

        dfs(0, target, [])

        return res