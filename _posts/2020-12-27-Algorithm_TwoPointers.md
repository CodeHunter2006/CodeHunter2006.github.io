---
layout: post
title: "Algorithm Two Pointers"
date: 2020-12-27 09:00:00 +0800
tags: Algorithm Leetcode
---

记录 Two Pointers 的算法实现

### "实现 memcpy" C++

```C++
// 内存拷贝函数，源的内容允许被覆盖，但是目标的内容要完整
void* myMemcpy(void *dest, const void* src, unsigned int count) {
	if (dest == nullptr || src == nullptr || dest == src) return dest;

	char *pDest = (char *)dest;
	char *pSrc = (char *)src;
	if (pDest > pSrc && dest < (pSrc + count)) {
		pDest += count - 1;
		pSrc += count - 1;
		while (count--) {
			*pDest-- = *pSrc--;
		}
	} else {
		while (count--) {
			*pDest++ = *pSrc++;
		}
	}
	return dest;
}
```

### "4. Median of Two Sorted Arrays"

```Go
func findMedianSortedArrays(nums1 []int, nums2 []int) float64 {
    m, n := len(nums1), len(nums2)
    total := m + n
    if total == 0 {
        return 0.0
    }

    targetIndex := (total - 1)/2
    targetEvenIndex := total/2
    var ret float64

    index1, index2 := 0, 0
    curIndex := 0

    for curIndex <= targetEvenIndex {
        curVal := 0
        if index1 < len(nums1) && index2 < len(nums2) {
            if nums1[index1] < nums2[index2] {
                curVal = nums1[index1]
                index1++
            } else {
                curVal = nums2[index2]
                index2++
            }
        } else if index1 < len(nums1) {
            curVal = nums1[index1]
            index1++
        } else {
            curVal = nums2[index2]
            index2++
        }

        if total%2 == 1 {
            if curIndex == targetIndex {
                return float64(curVal)
            }
        } else {
            if curIndex == targetIndex {
                ret += float64(curVal)
            } else if curIndex == targetEvenIndex {
                ret += float64(curVal)
                return ret/2.0
            }
        }

        curIndex++
    }

    return ret
}
```

### "11. Container With Most Water"

```Go
func min(a, b int) int {
    if a <= b {
        return a
    } else {
        return b
    }
}

func max(a, b int) int {
    if a >= b {
        return a
    } else {
        return b
    }
}

func maxArea(height []int) int {
    res, l, r := 0, 0, len(height) - 1
    for l < r {
        low := min(height[l], height[r])
        res = max(res, (r - l) * low)
        if height[l] == low {
            for l < r && height[l] <= low {
                l++
            }
        } else {
            for l < r && height[r] <= low {
                r--
            }
        }
    }

    return res
}
```

### "15. 3Sum"

```Go
func threeSum(nums []int) (ret [][]int) {
    n := len(nums)
    sort.Ints(nums)
    for l := 0; l < n; l++ {
        if l > 0 && nums[l] == nums[l-1] {
            continue
        }
        r := n-1

        for m := l+1; m < n; m++ {
            if m > l+1 && nums[m] == nums[m-1] {
                continue
            }

            for m < r && nums[l] + nums[m] + nums[r] > 0 {
                r--
            }
            if m == r {
                break
            } else if nums[l] + nums[m] + nums[r] == 0 {
                ret = append(ret, []int{nums[l], nums[m], nums[r]})
            }
        }
    }
    return ret
}
```

### "18. 4Sum"

```Go
func fourSum(nums []int, target int) (ret [][]int) {
    sort.Ints(nums)
    n := len(nums)

    for i := 0; i < n-3; i++ {
        if i > 0 && nums[i] == nums[i-1] || nums[i] + nums[n-3] + nums[n-2] + nums[n-1] < target {
            continue
        }

        for j := i+1; j < n-2; j++ {
            if j > i+1 && nums[j] == nums[j-1] || nums[i] + nums[j] + nums[n-2] + nums[n-1] < target {
                continue
            }

            l, r := j+1, n-1
            for l < r {
                sum := nums[i] + nums[j] + nums[l] + nums[r]
                if sum == target {
                    ret = append(ret, []int{nums[i], nums[j], nums[l], nums[r]})
                }

                if sum > target {
                    r--
                    for l < r && nums[r] == nums[r+1] {
                        r--
                    }
                } else {
                    l++
                    for l < r && nums[l] == nums[l-1] {
                        l++
                    }
                }
            }
        }
    }

    return ret
}
```

### "42. Trapping Rain Water" Golang

```Go
func max(a, b int) int {
    if a > b {
        return a
    }
    return b
}

func trap(height []int) (ret int) {
    sum := 0
    for lMax, rMax, l, r := 0, 0, 0, len(height)-1; l < r; {
        lMax = max(lMax, height[l])
        rMax = max(rMax, height[r])
        if height[l] < height[r] {
            sum += lMax - height[l]
            l++
        } else {
            sum += rMax - height[r]
            r--
        }
    }
    return sum
}
```

### "75. Sort Colors"

```Go
func sortColors(nums []int)  {
    n := len(nums)
    i, l, r := 0, 0, n-1

    for i <= r {
        for ; l < n && nums[l] == 0; l++ {}
        for i = l; i < n && nums[i] == 1; i++ {}
        for ; r >= 0 && nums[r] == 2; r-- {}

        if i > r { break }

        if nums[i] == 0 && i > l {
            nums[i], nums[l] = nums[l], nums[i]
        } else if nums[i] == 2 && i < r {
            nums[i], nums[r] = nums[r], nums[i]
        }
    }
}
```

### "457. Circular Array Loop"

```C++
int getIndex(const int &i, const vector<int>& nums) {
    int n = nums.size();
    int step = i + nums[i];
    while(step < 0)
        step += n;
    return step%n;
}
bool circularArrayLoop(vector<int>& nums) {
    for ( int i=0 ; i<nums.size() ; i++ ) {
        // slow, fast index pointer to know there is a circle or not.
        int slow = i, fast = i;
        // "nums[slow] * nums[fast] > 0" to keep same direction and skip checked indices
        while ( nums[slow] * nums[fast] > 0 && nums[fast] * nums[getIndex(fast, nums)] > 0 ) {
            slow = getIndex(slow, nums);
            fast = getIndex(getIndex(fast, nums), nums);
            if ( slow == fast ) {
                // if circle length == 1
                if ( slow == getIndex(slow, nums) )
                    break;
                return true;
            }
        }

        slow = i;
        fast = getIndex(i, nums);
        // mark checked indices
        while ( nums[slow] * nums[fast] > 0 ) {
            nums[slow] = 0;
            slow = fast;
            fast = getIndex(slow, nums);
        }
    }
    return false;
}
```

```Go
func circularArrayLoop(nums []int) bool {
    n := len(nums)
    next := func(cur int) int {
        return ((cur+nums[cur])%n + n) % n
    }

    for i, num := range nums {
        if num == 0 {
            continue
        }
        slow, fast := i, next(i)
        for nums[slow]*nums[fast] > 0 && nums[slow]*nums[next(fast)] > 0 {
            if slow == fast {
                if slow == next(slow) {
                    break
                }
                return true
            }
            slow = next(slow)
            fast = next(next(fast))
        }

        for nums[i]*nums[next(i)] > 0 {
            nums[i], i = 0, next(i)
        }
    }
    return false
}
```

### "611. Valid Triangle Number"

```Go
func triangleNumber(nums []int) (ret int) {
    n := len(nums)
    sort.Ints(nums)
    for i, v := range nums {
        k := i
        for j := i+1; j < n; j++ {
            for ; k+1 < n && nums[k+1] < v+nums[j]; k++ {}
            ret += max(k-j, 0)
        }
    }
    return ret
}
```

### "719. Find K-th Smallest Pair Distance"

```Go
func smallestDistancePair(nums []int, k int) int {
    n := len(nums)
    sort.Ints(nums)
    lo, hi := -1, nums[n-1]-nums[0]
    for lo+1 < hi {
        mid := (lo+hi)>>1
        count, l := 0, 0
        for r := 0; r < n; r++ {
            for ; nums[r]-nums[l] > mid; l++ {}
            count += r-l
        }
        if count >= k {
            hi = mid
        } else {
            lo = mid
        }
    }
    return hi
}
```
