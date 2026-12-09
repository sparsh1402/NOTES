# Trapping Rain Water

**Topic:** Two Pointers · **Difficulty:** Hard · **Status:** Solved independently (no hints, ~20 min)

---

## Quick Revision

| | |
|---|---|
| **Pattern** | Water on bar `i` = `min(tallest on its left, tallest on its right) - height[i]` (0 if negative). Two pointers remove the need for both maxima |
| **Core** | `left = 0, right = n-1`. If `h[left] < h[right]`: `leftMax = max(leftMax, h[left])`, `water += leftMax - h[left]`, `left++`. Else mirror on the right |
| **Key insight** | If `h[left] < h[right]`, a bar at least that tall exists on the right, so `leftMax` alone limits the water at `left` |
| **Complexity** | O(n) time, O(1) space. Steps up: brute force O(n²) → prefix/suffix max arrays O(n) time, O(n) space → two pointers |
| **Traps** | End bars hold no water; max answer is `(n-2) * 10^5 ≈ 2.0 * 10^9`, which fits in `int` but only just (limit ≈ 2.1 * 10^9) |

**Edge cases:** `[5] → 0`, `[2,1,3,1,7] → 3`, `[1,2,3,4,5] → 0` (no right wall), `[5,0,0,0,5] → 15`.

---

## Code

```java
public int trap(int[] height) {
    int left = 0, right = height.length - 1;
    int leftMax = 0, rightMax = 0;
    int water = 0;                                  // max (n-2) * 10^5 < 2^31 - 1: fits in int
    while (left < right) {
        if (height[left] < height[right]) {         // a taller bar exists on the right,
            leftMax = Math.max(leftMax, height[left]);   // so leftMax alone limits this column
            water += leftMax - height[left];
            left++;
        } else {                                    // mirror: leftMax side is at least as tall
            rightMax = Math.max(rightMax, height[right]);
            water += rightMax - height[right];
            right--;
        }
    }
    return water;
}
```
