# Merge Intervals

**Topic:** Intervals (Sorting) · **Difficulty:** Medium · **Status:** Solved with guidance (~27 min)

---

## Quick Revision

| | |
|---|---|
| **Pattern** | Sort by start, keep one "current" interval, extend it or close it |
| **Core** | Next start `<=` current end → `end = max(end, nextEnd)`; else push current, start a new one. Push the last one after the loop |
| **Key insight** | After sorting, an interval can only overlap the one being built, so one pass is enough |
| **Complexity** | O(n log n) time; O(n) output plus up to O(n) extra for TimSort on an `int[][]` |
| **Traps** | Input is **not** sorted; touching ends merge (`<=`, not `<`); nested `[1,15],[2,6]` needs `max`; push once per finished interval, not on every merge; writing into `intervals[i]` changes the caller's data |

**Edge cases to name up front:** `[[8,10],[1,3],[2,6]] → [[1,6],[8,10]]` (unsorted), `[[1,15],[2,6]] → [[1,15]]` (nested), `[[1,4],[4,5]] → [[1,5]]` (touching), one interval.

---

## Code

```java
public int[][] merge(int[][] intervals) {
    int[][] sorted = intervals.clone();                       // don't reorder the caller's array
    Arrays.sort(sorted, (a, b) -> Integer.compare(a[0], b[0]));
    List<int[]> merged = new ArrayList<>();
    int start = sorted[0][0], end = sorted[0][1];
    for (int i = 1; i < sorted.length; i++) {
        if (sorted[i][0] <= end) {
            end = Math.max(end, sorted[i][1]);                // overlapping or touching
        } else {
            merged.add(new int[]{start, end});
            start = sorted[i][0];
            end = sorted[i][1];
        }
    }
    merged.add(new int[]{start, end});
    return merged.toArray(new int[0][]);
}
```
