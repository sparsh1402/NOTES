# Meeting Rooms II

**Topic:** Intervals (Counting overlaps) · **Difficulty:** Medium · **Status:** Solved independently (1 guiding question, ~25 min)

---

## Quick Revision

| | |
|---|---|
| **Pattern** | Rooms needed = the most meetings running at once. Sort starts and ends separately and sweep |
| **Core** | For each start: free every room whose end `<=` this start (`rooms--`, `j++`), then `rooms++`, `best = max` |
| **Key insight** | Which meeting ends doesn't matter, only **when** rooms free up, so starts and ends can be sorted independently |
| **Complexity** | O(n log n) time; O(n) extra for the two arrays (sorting `int[]` adds only O(log n)) |
| **Traps** | Touching meetings share a room: free when `end <= start`; when a room frees, the same start still needs a room; stop once all starts are placed (remaining ends only lower the count) |

**Edge cases:** `[[2,3],[3,6]] → 1` (touching), `[[1,61]] → 1`, `[[1,10],[2,9],[3,8]] → 3` (all overlap), `[[1,10],[2,3],[3,5],[4,6]] → 3` (free and start at the same time).

**Alternative:** sort meetings by start and keep a min-heap of end times; reuse the room at the top when it has freed. The heap size at the end is the answer. Same O(n log n).

---

## Code

```java
public int minMeetingRooms(int[][] intervals) {
    int n = intervals.length;
    int[] start = new int[n], end = new int[n];
    for (int i = 0; i < n; i++) {                // copies: caller's array untouched
        start[i] = intervals[i][0];
        end[i] = intervals[i][1];
    }
    Arrays.sort(start);                          // int[]: no comparator needed
    Arrays.sort(end);
    int rooms = 0, best = 0, j = 0;
    for (int i = 0; i < n; i++) {                // every start needs a room
        while (end[j] <= start[i]) {             // free rooms whose meeting has ended
            rooms--;
            j++;
        }
        rooms++;
        best = Math.max(best, rooms);
    }
    return best;
}
```

**Heap version:**

```java
public int minMeetingRooms(int[][] intervals) {
    int[][] byStart = intervals.clone();
    Arrays.sort(byStart, (a, b) -> Integer.compare(a[0], b[0]));
    PriorityQueue<Integer> ends = new PriorityQueue<>();          // end times of rooms in use
    for (int[] m : byStart) {
        if (!ends.isEmpty() && ends.peek() <= m[0]) ends.poll();  // reuse the room that frees first
        ends.offer(m[1]);
    }
    return ends.size();
}
```
