# The Celebrity Problem

## Problem statement

There are `n` people at a party. A person is a **celebrity** if:

1. Every other person knows the celebrity.
2. The celebrity knows no one.

You are given an adjacency matrix `mat` where:

- `mat[i][j] == 1`: person `i` knows person `j`.
- `mat[i][j] == 0`: person `i` does not know person `j`.

Return the celebrity's index, or `-1` if no celebrity exists.

## Key observation: eliminate one person per comparison

Take two possible candidates, `a` and `b`, and inspect `mat[a][b]`:

- If it is `1`, then `a` knows `b`. So `a` cannot be the celebrity. Eliminate `a`.
- If it is `0`, then `a` does not know `b`. So `b` cannot be the celebrity (a celebrity must be known by everyone). Eliminate `b`.

One comparison always eliminates one person. After at most `n - 1` comparisons, at most one candidate remains.

## Java solution — two pointers

```java
class Solution {
    public int celebrity(int mat[][]) {
        int n = mat.length;
        if (n == 0) return -1;

        // Phase 1: Find a possible celebrity.
        int top = 0;
        int down = n - 1;

        while (top < down) {
            if (mat[top][down] == 1) {
                // top knows down, so top cannot be a celebrity.
                top++;
            } else {
                // top does not know down, so down cannot be a celebrity.
                down--;
            }
        }

        // The pointers meet at the only possible candidate.
        int candidate = top;

        // Phase 2: Verify the candidate.
        for (int i = 0; i < n; i++) {
            if (i == candidate) {
                continue; // Ignore the candidate's diagonal entry.
            }

            // Candidate must know nobody, and everybody must know candidate.
            if (mat[candidate][i] == 1 || mat[i][candidate] == 0) {
                return -1;
            }
        }

        return candidate;
    }
}
```

## Dry run

Input:

```text
mat = [
  [0, 1, 0],
  [0, 0, 0],
  [0, 1, 0]
]
```

Start with `top = 0` and `down = 2`.

| Comparison | Observation | Eliminate | Remaining pointers |
|---|---|---|---|
| `mat[0][2] = 0` | Person 0 does not know person 2 | Person 2 | `top = 0, down = 1` |
| `mat[0][1] = 1` | Person 0 knows person 1 | Person 0 | `top = 1, down = 1` |

The pointers meet, so person `1` is the candidate.

Verify person 1:

- Row 1 is all zero (excluding the diagonal): person 1 knows nobody.
- Column 1 contains 1 for every other person: everybody knows person 1.

Therefore, return `1`.

## Why the verification condition uses OR

For every other person `i`, both requirements must hold:

- `mat[candidate][i] == 0` — the candidate does not know person `i`.
- `mat[i][candidate] == 1` — person `i` knows the candidate.

If either requirement fails, the candidate is not a celebrity:

```java
if (mat[candidate][i] == 1 || mat[i][candidate] == 0) {
    return -1;
}
```

Using `&&` here would be wrong: even one failed condition disqualifies the candidate.

## Complexity analysis

- **Time:** `O(n)`. Candidate elimination takes at most `n - 1` comparisons, and verification scans at most `n - 1` people.
- **Auxiliary space:** `O(1)`. Only a few integer variables are used.

## Common mistakes

1. **Checking the reverse matrix entry during elimination:** it is unnecessary. `mat[a][b]` alone is enough to eliminate either `a` or `b`.
2. **Moving pointers outward:** do not decrement `top` or increment `down`. The pointers move inward until they meet.
3. **Skipping verification:** elimination finds only a *possible* celebrity. Always verify the candidate.
4. **Using AND in the verification failure condition:** use OR because either failed celebrity rule is enough to return `-1`.
5. **Forgetting the diagonal:** skip `i == candidate`; the candidate's self-relationship is irrelevant.

## Remember

- `mat[a][b] == 1` → eliminate `a`.
- `mat[a][b] == 0` → eliminate `b`.
- Then verify the remaining candidate's row and column.
