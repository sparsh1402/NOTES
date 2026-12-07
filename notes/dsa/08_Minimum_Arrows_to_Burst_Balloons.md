# Minimum Number of Arrows to Burst Balloons

**Topic:** Intervals (Greedy) · **Difficulty:** Medium · **Status:** Solved; comparator bug fixed with guidance (~35 min)

---

## Quick Revision

| | |
|---|---|
| **Pattern** | Greedy: sort by **end**, shoot at the current end, new arrow only when a balloon starts after it |
| **Core** | `arrowAt = first end`; for the rest: `start > arrowAt` → `arrows++`, `arrowAt = end` |
| **Key insight** | Sorting by end means the arrow never has to move left, so no running minimum is needed |
| **Complexity** | O(n log n) time; O(n) extra for TimSort on an `int[][]` |
| **Traps** | Values span the **full `int` range**: `a[1] - b[1]` overflows, use `Integer.compare`; a comparator must return **0** for equal keys (`a < b ? -1 : 1` crashes TimSort with "Comparison method violates its general contract!"); touching **counts** here, so strict `>` |

**Edge cases:** `[[1,16],[2,8],[3,6]] → 1` (nested), `[[1,2]] → 1`, `[[1,2],[2,3]] → 1` (touching), `[[-2^31,-2^31+1],[2^31-2,2^31-1]] → 2` (full range).

**Same family:** Non-overlapping Intervals uses the same sort-by-end greedy, but there touching does **not** count.

---

## Code

```java
public int findMinArrowShots(int[][] points) {
    int[][] sorted = points.clone();                              // caller's order untouched
    Arrays.sort(sorted, (a, b) -> Integer.compare(a[1], b[1]));   // never a[1] - b[1]: overflows
    int arrows = 1;
    int arrowAt = sorted[0][1];                                   // shoot at the earliest end
    for (int i = 1; i < sorted.length; i++) {
        if (sorted[i][0] > arrowAt) {                             // starts after the arrow: new arrow
            arrows++;
            arrowAt = sorted[i][1];
        }                                                         // else: already burst (touching counts)
    }
    return arrows;
}
```
