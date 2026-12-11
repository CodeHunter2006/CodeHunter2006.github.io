---
layout: post
title: "Algorithm Linked List"
date: 2021-01-02 09:00:00 +0800
tags: Algorithm Leetcode
---

记录 Linked List 的算法实现

### "19. Remove Nth Node From End of List"

```Go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func removeNthFromEnd(head *ListNode, n int) *ListNode {
    tmpHead := &ListNode{Next: head}
    p1, p2 := tmpHead, tmpHead

    for cnt := 0; cnt < n; cnt++ {
        p2 = p2.Next
    }

    for p2.Next != nil {
        p1, p2 = p1.Next, p2.Next
    }

    tmp := p1.Next.Next
    p1.Next = tmp

    return tmpHead.Next
}
```

### "82. Remove Duplicates from Sorted List II"

```Go
func deleteDuplicates(head *ListNode) *ListNode {
    dummyHead := &ListNode{ Val: -101, Next: head }
    for preTail, cur := dummyHead, head; cur != nil; {
        if cur.Next != nil && cur.Val == cur.Next.Val {
            curVal := cur.Val
            for cur != nil && cur.Val == curVal {
                cur = cur.Next
            }
            preTail.Next = cur
        } else {
            preTail = cur
            cur = cur.Next
        }
    }
    return dummyHead.Next
}
```

### "24. Swap Nodes in Pairs"

```Go
func swapPairs(head *ListNode) (ret *ListNode) {
    dummy := &ListNode{Next: head}
    pre, cur := dummy, head

    for cur != nil && cur.Next != nil {
        next := cur.Next
        pre.Next = next
        cur.Next = next.Next
        next.Next = cur
        pre, cur = cur, cur.Next
    }

    return dummy.Next
}
```

### "25. Reverse Nodes in k-Group"

```Go
func reverseKGroup(head *ListNode, k int) *ListNode {
    dummy := &ListNode{Next: head}
    pre := dummy

    for head != nil {
        tail := pre
        for i := 0; i < k; i++ {
            tail = tail.Next
            if tail == nil {
                return dummy.Next
            }
        }

        next := tail.Next
        head, tail = reverse(head, tail)
        pre.Next = head
        tail.Next = next
        pre = tail
        head = next
    }

    return dummy.Next
}

func reverse(head, tail *ListNode) (newHead, newTail *ListNode) {
    pre, cur := (*ListNode)(nil), head

    for pre != tail {
        tmp := cur.Next
        cur.Next = pre
        pre = cur
        cur = tmp
    }

    return tail, head
}
```

### "92. Reverse Linked List II"

```Go
func reverseBetween(head *ListNode, left int, right int) *ListNode {
    dummyHead := &ListNode{Next: head}
    pre1 := dummyHead
    for _ = range (left-1) {
        pre1 = pre1.Next
    }
    cur2 := pre1.Next
    for _ = range (right-left) {
        cur2 = cur2.Next
    }

    tmp := cur2.Next
    cur1 := pre1.Next

    // 断开连接，避免 reverse 出错
    cur2.Next = nil

    reverse(cur1, cur2)

    pre1.Next = cur2
    cur1.Next = tmp

    return dummyHead.Next
}

func reverse(head, tail *ListNode) {
    pre, cur := (*ListNode)(nil), head
    for cur != nil {
        tmp := cur.Next
        cur.Next = pre
        pre = cur
        cur = tmp
    }
}
```

### "138. Copy List with Random Pointer"

```Go
// hash map
var gMap = make(map[*Node]*Node)
func copyRandomList(head *Node) *Node {
    if head == nil {
        return nil
    } else if gMap[head] != nil {
        return gMap[head]
    }
    newNode := &Node{ Val: head.Val }
    gMap[head] = newNode
    newNode.Next = copyRandomList(head.Next)
    newNode.Random = copyRandomList(head.Random)
    return newNode
}
```

```Go
// link node
func copyRandomList(head *Node) *Node {
    if head == nil {
        return nil
    }
    for cur := head; cur != nil; cur = cur.Next.Next {
        cur.Next = &Node{ Val: cur.Val, Next: cur.Next }
    }
    for cur := head; cur != nil; cur = cur.Next.Next {
        if cur.Random != nil {
            cur.Next.Random = cur.Random.Next
        }
    }
    newHead := &Node{}
    for cur, pre := head, newHead; cur != nil; cur, pre = cur.Next, pre.Next {
        pre.Next, cur.Next = cur.Next, cur.Next.Next
    }
    return newHead.Next
}
```

### "142. Linked List Cycle II" Golang

```Go
func detectCycle(head *ListNode) *ListNode {
    fast, slow := head, head
    for fast != nil {
        if fast.Next == nil {
            return nil
        }
        slow, fast = slow.Next, fast.Next.Next

        if slow == fast {
            break
        }
    }

    if fast == nil {
        return nil
    }

    for fast = head; fast != slow; fast, slow = fast.Next, slow.Next{}

    return fast
}
```

### "148. Sort List"

```Go
func sortList(head *ListNode) *ListNode {
    return sort(head, nil)
}

func sort(head, tail *ListNode) *ListNode {
    if head == nil {
        return head
    } else if head.Next == tail {
        head.Next = nil
        return head
    }
    slow, fast := head, head.Next
    for fast != tail {
        slow, fast = slow.Next, fast.Next
        if fast != tail {
            fast = fast.Next
        }
    }

    return merge(sort(head, slow), sort(slow, tail))
}

func merge(h1, h2 *ListNode) *ListNode {
    dummyHead := &ListNode{}
    pre := dummyHead
    for h1 != nil && h2 != nil {
        if h1.Val < h2.Val {
            pre.Next, h1 = h1, h1.Next
        } else {
            pre.Next, h2 = h2, h2.Next
        }
        pre = pre.Next
    }
    if h1 != nil {
        pre.Next = h1
    } else if h2 != nil {
        pre.Next = h2
    }
    return dummyHead.Next
}
```

```Go
func sortList(head *ListNode) *ListNode {
    dummyHead := &ListNode{Next: head}
    length := 0
    for cur := head; cur != nil; length, cur = length+1, cur.Next {}

    for interval := 1; interval < length; interval <<= 1 {
        pre, cur := dummyHead, dummyHead.Next
        for cur != nil {
            h1 := cur
            for i := 1; i < interval && cur.Next != nil; i++ {
                cur = cur.Next
            }
            h2 := cur.Next
            cur.Next = nil
            cur = h2
            for i := 1; i < interval && cur != nil && cur.Next != nil; i++ {
                cur = cur.Next
            }

            var next *ListNode
            if cur != nil {
                next = cur.Next
                cur.Next = nil
            }

            pre.Next = merge(h1, h2)

            for pre.Next != nil {
                pre = pre.Next
            }
            cur = next
        }
    }

    return dummyHead.Next
}
```

### "160. Intersection of Two Linked Lists"

```Go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func getIntersectionNode(headA, headB *ListNode) *ListNode {
    p1, p2 := headA, headB
    for p1 != p2 {
        if p1 == nil {
            p1 = headB
        } else {
            p1 = p1.Next
        }
        if p2 == nil {
            p2 = headA
        } else {
            p2 = p2.Next
        }
    }
    return p1
}
```

### "239. Sliding Window Maximum" Golang

```Go
func maxSlidingWindow(nums []int, k int) []int {
    l := list.New()

    push := func(i int) {
        for l.Len() > 0 && nums[l.Back().Value.(int)] <= nums[i] {
            l.Remove(l.Back())
        }
        l.PushBack(i)
    }

    pop := func(i int) {
        for l.Len() > 0 && l.Front().Value.(int) <= i-k {
            l.Remove(l.Front())
        }
    }

    for i := 0; i < k; i++ {
        push(i)
    }
    ret := make([]int, 1, len(nums)-k+1)
    ret[0] = nums[l.Front().Value.(int)]

    for i := k; i < len(nums); i++ {
        push(i)
        pop(i)
        ret = append(ret, nums[l.Front().Value.(int)])
    }

    return ret
}
```

### "剑指 Offer 22. 链表中倒数第 k 个节点"

```Go
// revert linkedlist
func getKthFromEnd(head *ListNode, k int) (ret *ListNode) {
    revert := func(head *ListNode, maxCount int) (newHead *ListNode) {
        for ; head != nil && maxCount > 0; maxCount-- {
            tmp := head.Next
            head.Next = newHead
            newHead, head = head, tmp
        }
        return newHead
    }
    ret = revert(head, math.MaxInt32)
    return revert(ret, k)
}
```

```Go
// TwoPointers
func getKthFromEnd(head *ListNode, k int) (ret *ListNode) {
    slow, fast := head, head
    for ; k > 0; k-- {
        fast = fast.Next
    }
    for fast != nil {
        slow, fast = slow.Next, fast.Next
    }
    return slow
}
```
