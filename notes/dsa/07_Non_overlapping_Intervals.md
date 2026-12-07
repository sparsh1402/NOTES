# Non-overlapping Intervals

**Topic:** Intervals (Greedy) · **Difficulty:** Medium · **Status:** Solved independently (no hints, ~28 min)

---

## Quick Revision

| | |
|---|---|
| **Pattern** | Greedy: sort by **end**, keep an interval if it starts at or after the last kept end, otherwise remove it |
| **Core** | `lastEnd = first end`; for the rest: `start < lastEnd` → `removed++`; else `lastEnd = end` |
| **Key insight** | The interval that ends earliest leaves the most room for the rest; any optimal answer can swap its first pick for it without losing anything |
| **Complexity** | O(n log n) time; O(n) extra for TimSort on an `int[][]` (plus the copy) |
| **Traps** | Here touching `[1,2],[2,3]` do **not** overlap, so strict `<` (Merge/Insert Interval used `<=`); sorting by start fails on `[[1,6],[3,4],[5,6]]` (gives 2, answer 1) |

**Variant:** if touching counts as overlapping, change `<` to `<=`. Same greedy solves Minimum Number of Arrows to Burst Balloons.

---

## Code

Counts the intervals kept, then returns `n - kept`.

```java
public int eraseOverlapIntervals(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[1], b[1]));  // sorts the caller's array in place
    int[] last = intervals[0].clone();
    int count = 1;                                                  // intervals kept
    for (int i = 1; i < intervals.length; i++) {
        if (intervals[i][0] >= last[1]) {                           // touching or after: keep it
            last = intervals[i].clone();
            count++;
        }
    }
    return intervals.length - count;
}
```

To leave the caller's order untouched, sort `intervals.clone()` instead. A plain `int lastEnd` can replace the `last` array, since it is never modified.
