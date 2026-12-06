# Insert Interval

**Topic:** Intervals · **Difficulty:** Medium · **Status:** Solved with guidance (~32 min)

---

## Quick Revision

| | |
|---|---|
| **Pattern** | Input is already sorted and non-overlapping, so one left-to-right pass in three phases, no sort |
| **Core** | 1) copy while `end < newStart`; 2) while `start <= newEnd`: `newStart = min`, `newEnd = max`; push merged; 3) copy the rest |
| **Key insight** | An interval overlaps the new one only if **both** `end >= newStart` and `start <= newEnd`; phase 1 handles the first test, phase 2 the second |
| **Complexity** | O(n) time; O(1) extra (output not counted). Add-then-sort-then-merge works but costs O(n log n) |
| **Traps** | `intervals` can be **empty**; strict `<` in phase 1 so touching intervals merge; don't write into the caller's `newInterval` |

**Edge cases to name up front:** `[] + [5,7] → [[5,7]]`, `[[1,2],[5,7],[9,10]] + [3,4] → [[1,2],[3,4],[5,7],[9,10]]` (fits a gap), before all, after all, `[[1,3],[6,9]] + [0,20] → [[0,20]]` (covers everything).

---

## Code

```java
public int[][] insert(int[][] intervals, int[] newInterval) {
    List<int[]> res = new ArrayList<>();
    int n = intervals.length, i = 0;
    int start = newInterval[0], end = newInterval[1];   // copies: caller's array untouched
    while (i < n && intervals[i][1] < start) {           // 1. ends before the new one starts
        res.add(intervals[i++]);
    }
    while (i < n && intervals[i][0] <= end) {            // 2. overlaps or touches
        start = Math.min(start, intervals[i][0]);
        end = Math.max(end, intervals[i][1]);
        i++;
    }
    res.add(new int[]{start, end});
    while (i < n) {                                      // 3. starts after the new one ends
        res.add(intervals[i++]);
    }
    return res.toArray(new int[0][]);
}
```
