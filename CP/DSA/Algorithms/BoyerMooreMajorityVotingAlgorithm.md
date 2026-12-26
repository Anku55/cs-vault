# Boyer–Moore Majority Voting Algorithm

> **DSA Pattern:** Array / Greedy / Frequency / Voting  
> **Technique:** Candidate Selection + Pair Cancellation  
> **Time Complexity:** `O(N)`  
> **Auxiliary Space:** `O(1)`

---

## 1. What is Boyer–Moore Majority Voting Algorithm?

Boyer–Moore Majority Voting Algorithm is an efficient algorithm used to find the **majority element** in an array.

A majority element is an element that appears strictly more than `N/2` times.

For example:

```text
Input:  [2, 2, 1, 1, 1, 2, 2]
Output: 2

Frequency of 2 = 4
N = 7
N / 2 = 3

Since 4 > 3, 2 is the majority element.
```

### Why do we need this algorithm?

Traditional approaches:

| Approach | Time | Space |
|---|---|---|
| Brute Force | O(N²) | O(1) |
| Sorting | O(N log N) | Depends on sorting |
| Hash Map | O(N) | O(N) |
| Boyer–Moore | O(N) | O(1) |

The main advantage is finding a majority candidate in linear time with constant auxiliary space.

---

## 2. Core Intuition — Cancellation Technique

The entire algorithm is based on one observation:

**If an element appears more than N/2 times, it cannot be completely eliminated by pairing it with all the other elements.**

Think of it as a voting system:

- Every occurrence of the current candidate gives it one vote.
- Every different element cancels one vote.
- When the vote count becomes zero, the previous candidate is eliminated.
- The next element becomes the new candidate.

### Example

```text
Array = [2, 2, 1, 1, 1, 2, 2]
```

Different elements cancel each other.

```text
(2, 1) -> Cancel
(2, 1) -> Cancel
(1, 2) -> Cancel

Remaining: 2, 2
```

The majority element survives because its frequency is greater than the combined frequency of all other elements.

**Important:** Cancellation is conceptual. The algorithm does not actually modify or delete array elements.

---

## 3. Algorithm

Maintain two variables:

- `candidate`: Current potential majority element.
- `count`: Current voting balance of the candidate.

### Steps

1. Initialize `candidate` and `count = 0`.
2. Traverse the array.
3. If `count == 0`, select the current element as the candidate and set `count = 1`.
4. If the current element equals the candidate, increment `count`.
5. Otherwise, decrement `count`.
6. After traversal, the candidate is the potential majority element.
7. If majority existence is not guaranteed, perform a second traversal to verify its actual frequency.

---

## 4. C++ Implementation

### Standard Implementation

```cpp
int majorityElement(vector<int>& nums) {
    int candidate = 0;
    int count = 0;

    for (int num : nums) {
        if (count == 0) {
            candidate = num;
            count = 1;
        }
        else if (num == candidate) {
            count++;
        }
        else {
            count--;
        }
    }

    return candidate;
}
```

This implementation assumes that a majority element is guaranteed to exist.

### Implementation With Verification

Use this version when the problem does not guarantee that a majority element exists.

```cpp
int majorityElement(vector<int>& nums) {
    int candidate = 0;
    int count = 0;

    // Phase 1: Find potential candidate
    for (int num : nums) {
        if (count == 0) {
            candidate = num;
            count = 1;
        }
        else if (num == candidate) {
            count++;
        }
        else {
            count--;
        }
    }

    // Phase 2: Verify candidate
    int frequency = 0;

    for (int num : nums) {
        if (num == candidate) {
            frequency++;
        }
    }

    if (frequency > nums.size() / 2)
        return candidate;

    return -1;
}
```

---

## 5. Dry Run

Consider:

```text
nums = [2, 2, 1, 1, 1, 2, 2]
```

| Step | Current Element | Candidate | Count | Action |
|---|---:|---:|---:|---|
| 1 | 2 | 2 | 1 | New candidate |
| 2 | 2 | 2 | 2 | Increment |
| 3 | 1 | 2 | 1 | Decrement |
| 4 | 1 | 2 | 0 | Decrement |
| 5 | 1 | 1 | 1 | New candidate |
| 6 | 2 | 1 | 0 | Decrement |
| 7 | 2 | 2 | 1 | New candidate |

Final candidate = `2`

Actual frequency of 2 = 4.

Since `4 > 7/2`, the majority element is `2`.

---

## 6. Why Does It Work? — Correctness

Suppose an array has N elements and an element X appears more than N/2 times.

The algorithm effectively removes pairs of different elements.

Every cancellation removes:
- One occurrence of the current candidate.
- One occurrence of a different element.

Since X appears more than half the time, the number of non-X elements is smaller than the number of X elements.

Therefore, X cannot be completely eliminated through pair cancellation.

Hence, if a majority element exists, the final candidate must be that majority element.

**Limitation:** If no majority element exists, the algorithm can still return a candidate. That is why verification is necessary unless the problem guarantees majority existence.

---

## 7. Complexity Analysis

| Complexity | Value | Reason |
|---|---|---|
| Time | O(N) | One traversal for candidate selection |
| Time with verification | O(2N) = O(N) | One additional traversal |
| Auxiliary Space | O(1) | Only a constant number of variables |

---

## 8. Extension — Majority Element More Than N/3

The same idea can be extended to find elements appearing more than `N/3` times.

### Important Observation

There can be **at most two elements** appearing more than N/3 times.

Why?

If three different elements each appeared more than N/3 times, their combined frequency would exceed N, which is impossible.

Therefore, maintain:

- `candidate1`, `count1`
- `candidate2`, `count2`

When the current element matches neither candidate and both counts are positive, decrement both counts.

Finally, verify the frequencies of both candidates in a second pass.

### Generalization

For finding elements appearing more than `N/K` times:

- Maintain at most `K - 1` candidates.
- Use a generalized cancellation technique.
- Verify all remaining candidates after the first pass.

---

## 9. Important Edge Cases

| Case | Input | Expected Result |
|---|---|---|
| Single element | `[5]` | 5 |
| All elements same | `[3,3,3,3]` | 3 |
| Majority at beginning | `[2,2,2,1,3]` | 2 |
| Majority at end | `[1,2,2,2,2]` | 2 |
| Negative elements | `[-1,-1,2,-1]` | -1 |
| No majority | `[1,2,3,4]` | No majority |

---

## 10. Common Mistakes

1. Assuming a majority element always exists.
2. Forgetting to verify the candidate when the problem does not guarantee a majority.
3. Updating the candidate without checking whether `count == 0`.
4. Confusing majority element with the most frequent element.
5. Using `>= N/2` instead of strictly `> N/2`.
6. Confusing Boyer–Moore Majority Voting with Boyer–Moore String Matching. They are different algorithms.

---

## 11. When Should You Think About This Pattern?

Look for this technique when:

- The problem asks for an element appearing more than half the time.
- The required solution is O(N) time and O(1) extra space.
- You need to identify a dominant element in a stream.
- The problem asks for elements appearing more than N/3 times.
- Frequency counting with a Hash Map is not space-efficient enough.

**Pattern Recognition:** Majority threshold + constant-space requirement = Think Boyer–Moore Voting.

---

## 12. Practice Problems

### LeetCode

| # | Problem | Difficulty | Concept |
|---|---|---|---|
| 169 | Majority Element | Easy | Basic Boyer–Moore |
| 229 | Majority Element II | Medium | Two-candidate extension |
| 2780 | Minimum Index of a Valid Split | Medium | Majority candidate + prefix/suffix frequency |
| 1157 | Online Majority Element In Subarray | Hard | Advanced range majority queries |

**Recommended order:** 169 → 229 → 2780 → 1157.

Note: LC 1157 is an advanced range-query problem, not a direct application of the basic voting algorithm.

### Codeforces

Codeforces has fewer standard problems explicitly centered on the classic Boyer–Moore implementation. Practice majority/frequency problems and learn to identify when candidate cancellation is applicable.

Useful practice:

| Problem | Difficulty | Related Concept |
|---|---|---|
| [1512A – Spy Detected!](https://codeforces.com/problemset/problem/1512/A) | 800 | Frequency / identifying an outlier |
| [1360B – Honest Coach](https://codeforces.com/problemset/problem/1360/B) | 800 | Sorting / frequency-related array reasoning |

These are supplementary array problems, **not direct Boyer–Moore implementations**.

For more direct CF practice, use:
- [Codeforces Problemset — Majority](https://codeforces.com/problemset?tags=implementation)
- [Codeforces search — Boyer–Moore Voting](https://codeforces.com/search?query=majority%20element)

---

## 13. Revision Checklist

- [ ] Understand majority element: frequency > N/2.
- [ ] Understand candidate and count.
- [ ] Understand pair cancellation.
- [ ] Implement standard Boyer–Moore in C++ without looking at notes.
- [ ] Implement candidate verification.
- [ ] Solve LeetCode 169.
- [ ] Solve LeetCode 229.
- [ ] Solve LeetCode 2780.
- [ ] Understand the N/K generalization.
- [ ] Revisit the algorithm after 3–7 days.

---

## 14. Key Takeaways

| Concept | Remember |
|---|---|
| Majority definition | Frequency > N/2 |
| Main variables | Candidate + Count |
| Core technique | Pair Cancellation |
| Time Complexity | O(N) |
| Auxiliary Space | O(1) |
| Candidate verification | Required if majority is not guaranteed |
| N/3 extension | At most 2 candidates |
| N/K extension | At most K-1 candidates |

**One-line revision:**

Boyer–Moore Voting Algorithm finds a potential majority element by cancelling pairs of different elements while maintaining a candidate and its voting balance.

---

## References

- [LeetCode 169 — Majority Element](https://leetcode.com/problems/majority-element/)
- [LeetCode 229 — Majority Element II](https://leetcode.com/problems/majority-element-ii/)
- [Boyer–Moore Voting Algorithm — GeeksforGeeks](https://www.geeksforgeeks.org/theory-of-computation/boyer-moore-majority-voting-algorithm/)
- [Boyer–Moore Majority Vote — Algorithm Explanation](https://en.wikipedia.org/wiki/Boyer%E2%80%93Moore_majority_vote_algorithm)

