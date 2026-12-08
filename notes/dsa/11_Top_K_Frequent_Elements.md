# Top K Frequent Elements

**Topic:** Arrays & Hashing (Bucket sort / Heap) · **Difficulty:** Medium · **Status:** Solved independently (no hints, ~23 min)

---

## Quick Revision

| | |
|---|---|
| **Pattern** | Count with a map, then **bucket by frequency**: `buckets[f]` holds the values seen `f` times; walk `f` from n down to 1 until you have `k` |
| **Core** | `count.merge(x, 1, Integer::sum)`; `buckets = new List[n + 1]`; fill from the map; collect from the top bucket down, stop at `k` |
| **Key insight** | A frequency is always between 1 and n, so frequencies can index an array, avoiding a comparison sort |
| **Complexity** | O(n) time, O(n) space. Baselines: sort by frequency O(n log n); size-`k` min-heap O(n log k) |
| **Traps** | `k` can be as large as the number of **unique** values (return them all); stop both loops at `k`; `new List<Integer>[n]` is not allowed in Java, so `new List[n]` gives an unchecked warning |

**Streaming follow-up:** keep a **min**-heap of size `k`. Its root is the weakest of the current top `k`, so a new count is compared with it in O(1) and swapped in O(log k). O(n log k) time, O(k) heap space.

**Edge cases:** `[-1,0,-1,-1,3,2], k=1 → [-1]`, `[4,4,7,9], k=3 → [4,7,9]`, `[5,5,5,5], k=1 → [5]`.

---

## Code

```java
@SuppressWarnings("unchecked")
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> count = new HashMap<>();
    for (int x : nums) count.merge(x, 1, Integer::sum);
    List<Integer>[] buckets = new List[nums.length + 1];   // index = frequency (1..n)
    for (Map.Entry<Integer, Integer> e : count.entrySet()) {
        int f = e.getValue();
        if (buckets[f] == null) buckets[f] = new ArrayList<>();
        buckets[f].add(e.getKey());
    }
    int[] ans = new int[k];
    int idx = 0;
    for (int f = nums.length; f >= 1 && idx < k; f--) {    // highest frequency first
        if (buckets[f] == null) continue;
        for (int x : buckets[f]) {
            ans[idx++] = x;
            if (idx == k) break;
        }
    }
    return ans;
}
```

**Min-heap version (O(n log k)):**

```java
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> count = new HashMap<>();
    for (int x : nums) count.merge(x, 1, Integer::sum);
    PriorityQueue<Integer> heap = new PriorityQueue<>((a, b) -> Integer.compare(count.get(a), count.get(b)));
    for (int x : count.keySet()) {
        heap.offer(x);
        if (heap.size() > k) heap.poll();      // drop the weakest
    }
    int[] ans = new int[k];
    for (int i = 0; i < k; i++) ans[i] = heap.poll();
    return ans;
}
```
