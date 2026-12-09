# First Missing Positive

**Topic:** In-place (Cyclic sort) · **Difficulty:** Hard · **Status:** Solved independently (~22 min; duplicate check corrected with guidance)

---

## Quick Revision

| | |
|---|---|
| **Pattern** | The answer is always in `1..n+1`, so use the array itself as the lookup table: put each value `v` in `1..n` at index `v - 1`, then scan |
| **Core** | `while (nums[i] in 1..n && nums[nums[i]-1] != nums[i]) swap(i, nums[i]-1)`; then return the first `i + 1` where `nums[i] != i + 1`, else `n + 1` |
| **Key insight** | Each swap puts one value in its final slot for good, so there are at most n swaps in total: O(n) despite the inner loop |
| **Complexity** | O(n) time, O(1) extra space (works in place). Baselines: rescan for 1, 2, 3… is O(n²); HashSet is O(n) time but O(n) space |
| **Traps** | Duplicate check compares with the **target slot** `nums[nums[i]-1]`, not the neighbour `nums[i-1]` (crashes at `i = 0`, misses `[2,2]`-style loops); read the target index before overwriting `nums[i]`; the caller's array is rearranged |

**Edge cases:** `[-1,-2,-3] → 1`, `[1] → 2`, `[1,1] → 2`, `[2,2] → 1`, `[5,4,3,2,1] → 6` (exactly 1..n).

---

## Code

```java
public int firstMissingPositive(int[] nums) {
    int n = nums.length;
    for (int i = 0; i < n; i++) {
        // keep swapping until this slot holds something that can't or needn't move
        while (nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
            int target = nums[i] - 1;            // value v belongs at index v - 1
            int tmp = nums[target];
            nums[target] = nums[i];
            nums[i] = tmp;
        }
    }
    for (int i = 0; i < n; i++) {
        if (nums[i] != i + 1) return i + 1;      // first slot missing its value
    }
    return n + 1;                                // the array was exactly 1..n
}
```
