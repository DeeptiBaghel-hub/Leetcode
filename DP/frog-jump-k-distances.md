# Frog Jump with K Distances

## Problem Statement

A frog wants to climb a staircase with N steps.

You are given:
- An integer array `heights[]`, where `heights[i]` represents the height of the ith step.
- An integer `k`, representing the maximum number of steps the frog can jump forward.

The frog can jump from step `i` to any step in the range `[i+1, i+k]`, provided that the destination step exists.

The energy required for a jump from step `i` to step `j` is:

`abs(heights[i] - heights[j])`

Return the minimum energy required to reach the last step from the first step.

## Examples

### Example 1

Input:
heights = [10, 5, 20, 0, 15]
k = 2

Output:
15

Explanation:
- Step 0 -> Step 2: |10 - 20| = 10
- Step 2 -> Step 4: |20 - 15| = 5

Total energy = 10 + 5 = 15.

### Example 2

Input:
heights = [15, 4, 1, 14, 15]
k = 3

Output:
2

Explanation:
- Step 0 -> Step 3: |15 - 14| = 1
- Step 3 -> Step 4: |14 - 15| = 1

Total energy = 1 + 1 = 2.

### Example 3

Input:
heights = [15, 4, 1, 14, 15]
k = 4

Output:
0

Explanation:
The frog can directly jump from step 0 to step 4.

Energy = |15 - 15| = 0.

## Approach: Dynamic Programming

We will solve this problem using Dynamic Programming (DP).

### Step 1: Create DP Array

Create an array `dp[]`.

`dp[i]` represents the minimum energy required to reach the ith step from the 0th step.

### Step 2: Base Case

The frog starts at step 0, so:

`dp[0] = 0`

### Step 3: DP Transition

To reach step `i`, the frog can jump from any of the previous `k` steps.

For every valid previous step `j`, calculate:

`jumpEnergy = dp[j] + abs(heights[i] - heights[j])`

Choose the minimum energy among all possible jumps.

Formula:

`dp[i] = min(dp[j] + abs(heights[i] - heights[j]))`

Where:

`max(0, i-k) <= j < i`

### Step 4: Final Answer

Return:

`dp[n-1]`

This gives the minimum energy required to reach the last step.

## Java Code

class Solution {
    public int frogJump(int[] heights, int k) {

        int n = heights.length;

        int[] dp = new int[n];

        dp[0] = 0;

        for (int i = 1; i < n; i++) {

            int minEnergy = Integer.MAX_VALUE;

            for (int j = Math.max(0, i-k); j < i; j++) {

                int jumpEnergy = dp[j]
                    + Math.abs(heights[i] - heights[j]);

                minEnergy = Math.min(minEnergy, jumpEnergy);
            }

            dp[i] = minEnergy;
        }

        return dp[n-1];
    }
}

## Complexity Analysis

Time Complexity: O(N * K)

Reason:
For every step, we check at most K previous steps.

Space Complexity: O(N)

Reason:
We use a DP array of size N.

## Important Concepts Used

1. Dynamic Programming
2. Array Traversal
3. Nested Loops
4. Minimum Optimization

## Key Takeaway

At every step, check all possible previous K steps and calculate the energy required to reach the current step.

Store the minimum energy in the DP array.

Finally, return dp[n-1].

**Pattern:** Dynamic Programming - Frog Jump with K Distance.
