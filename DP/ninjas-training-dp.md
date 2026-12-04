# Ninja's Training: Dynamic Programming for Maximum Points

## Problem Statement

A ninja trains for `N` days. Each day, the ninja must perform exactly
one of three activities (0, 1, or 2). The array `points[day][activity]`
gives the points earned for that activity on that day.

The same activity cannot be performed on two consecutive days. Return
the maximum total points.

## Example

**Input**

``` java
int[][] points = {
    {1, 2, 5},
    {3, 1, 1},
    {3, 3, 3}
};
```

**Output**

``` text
11
```

**Explanation** - Day 0: Activity 2 = 5 points - Day 1: Activity 0 = 3
points - Day 2: Activity 1 = 3 points

Total = `5 + 3 + 3 = 11`.

------------------------------------------------------------------------

# 1. Recursion

## Intuition

Start from the last day and try all three activities.

-   `day`: current day.
-   `last`: activity that is not allowed on the current day.
-   `last = 3`: no activity is blocked.
-   After choosing an activity, pass it as `last` to the previous day's
    call.
-   Return the maximum points from all valid choices.

## Java Code

``` java
class Solution {
    // Finds the best score for one recursive state.
    private int solve(int day, int last, int[][] points) {
        // Stop at day zero because no earlier day remains.
        if (day == 0) {
            int best = 0;

            // Check every activity to find the best valid start.
            for (int activity = 0; activity < 3; activity++) {
                // Skip the blocked activity to prevent repetition.
                if (activity != last) {
                    // Keep the strongest allowed first-day score.
                    best = Math.max(best, points[0][activity]);
                }
            }

            // Return the best valid score for the first day.
            return best;
        }

        int best = 0;

        // Explore every activity because each choice can win.
        for (int activity = 0; activity < 3; activity++) {
            // Skip the blocked activity to preserve validity.
            if (activity != last) {
                // Add the chosen score to the earlier schedule.
                int candidate = points[day][activity]
                              + solve(day - 1, activity, points);

                // Keep the largest complete valid total.
                best = Math.max(best, candidate);
            }
        }

        // Return the strongest schedule for the state.
        return best;
    }

    // Returns the maximum merit points for all days.
    public int ninjaTraining(int[][] points) {
        int n = points.length;

        // Sentinel three leaves the final day unrestricted.
        return solve(n - 1, 3, points);
    }
}
```

## Recursion Walkthrough

For `solve(2, 3, points)`:

-   We are considering day 2.
-   `last = 3` means no activity is blocked.
-   We can choose activity 0, 1, or 2.
-   If we choose activity 0, the next call is `solve(1, 0, points)`.
-   If we choose activity 1, the next call is `solve(1, 1, points)`.
-   If we choose activity 2, the next call is `solve(1, 2, points)`.

The selected activity becomes blocked for the previous day, ensuring
that two consecutive days never use the same activity.

**Complexity** - Time: Exponential, because states can be recalculated
many times. - Auxiliary space: `O(N)` recursion stack.

------------------------------------------------------------------------

# 2. Memoization (Top-Down DP)

## Intuition

Recursion may calculate the same state multiple times. A state is
identified by `(day, last)`.

Store each answer in `dp[day][last]`: - `-1` means the state has not
been calculated. - If an answer is already stored, return it directly. -
Otherwise, calculate it, save it, and return it.

There are `N` days and 4 possible values of `last` (0, 1, 2, and 3), so
the DP array has size `N x 4`.

## Java Code

``` java
import java.util.Arrays;

class Solution {
    // Finds and stores the best score for one state.
    private int solve(
        int day,
        int last,
        int[][] points,
        int[][] dp
    ) {
        // Reuse a saved answer to avoid repeated work.
        if (dp[day][last] != -1) {
            return dp[day][last];
        }

        // Stop at day zero because no earlier day remains.
        if (day == 0) {
            int best = 0;

            // Check every activity to find the best valid start.
            for (int activity = 0; activity < 3; activity++) {
                // Skip the blocked activity to prevent repetition.
                if (activity != last) {
                    // Keep the strongest allowed first-day score.
                    best = Math.max(best, points[0][activity]);
                }
            }

            // Store the base answer for later cache hits.
            dp[day][last] = best;
            return dp[day][last];
        }

        int best = 0;

        // Explore every activity because each choice can win.
        for (int activity = 0; activity < 3; activity++) {
            // Skip the blocked activity to preserve validity.
            if (activity != last) {
                // Add the chosen score to the cached subproblem.
                int candidate = points[day][activity]
                              + solve(day - 1, activity, points, dp);

                // Keep the largest complete valid total.
                best = Math.max(best, candidate);
            }
        }

        // Store the completed state before returning.
        dp[day][last] = best;
        return dp[day][last];
    }

    // Returns the maximum merit points for all days.
    public int ninjaTraining(int[][] points) {
        int n = points.length;

        // Minus one marks every state as uncalculated.
        int[][] dp = new int[n][4];

        // Fill every row because Java starts with zeroes.
        for (int[] row : dp) {
            Arrays.fill(row, -1);
        }

        // Sentinel three leaves the final day unrestricted.
        return solve(n - 1, 3, points, dp);
    }
}
```

## Important Lines

**Initialize the DP array:**

``` java
int[][] dp = new int[n][4];

for (int[] row : dp) {
    Arrays.fill(row, -1);
}
```

**Check whether a state is already calculated:**

``` java
if (dp[day][last] != -1) {
    return dp[day][last];
}
```

**Save the calculated answer:**

``` java
dp[day][last] = best;
return dp[day][last];
```

**Complexity** - Time: `O(N x 4 x 3) = O(N)`. - Auxiliary space:
`O(N x 4)` DP array + `O(N)` recursion stack.

------------------------------------------------------------------------

# 3. Tabulation (Bottom-Up DP)

## Intuition

Tabulation removes recursion and calculates states iteratively.

1.  Create a 2D DP array of size `N x 4`.
2.  Fill the base row for day 0.
3.  Calculate each following day using the previous day's DP values.
4.  Return `dp[N - 1][3]`.

`dp[day][last]` means the maximum points up to `day`, when activity
`last` is not allowed on that day.

## Java Code

``` java
class Solution {
    // Returns the maximum merit points with tabulation.
    public int ninjaTraining(int[][] points) {
        int n = points.length;

        // Four columns preserve every forbidden choice.
        int[][] dp = new int[n][4];

        // Build the base row from valid first-day choices.
        dp[0][0] = Math.max(points[0][1], points[0][2]);
        dp[0][1] = Math.max(points[0][0], points[0][2]);
        dp[0][2] = Math.max(points[0][0], points[0][1]);
        dp[0][3] = Math.max(
            points[0][0],
            Math.max(points[0][1], points[0][2])
        );

        // Move forward because every earlier row is ready.
        for (int day = 1; day < n; day++) {
            // Calculate all four forbidden-activity states.
            for (int last = 0; last < 4; last++) {
                // Try every activity because any choice can win.
                for (int activity = 0; activity < 3; activity++) {
                    // Skip repetition to keep the schedule valid.
                    if (activity != last) {
                        // Add the score to the matching prior state.
                        int candidate = points[day][activity]
                                      + dp[day - 1][activity];

                        // Keep the largest total for the state.
                        dp[day][last] = Math.max(
                            dp[day][last], candidate
                        );
                    }
                }
            }
        }

        // Sentinel three represents no final restriction.
        return dp[n - 1][3];
    }
}
```

## Base Case Explained

For day 0:

  State        Meaning                  Calculation   Value
  ------------ --------------------- -------------- -------
  `dp[0][0]`   Activity 0 blocked         max(2, 5)       5
  `dp[0][1]`   Activity 1 blocked         max(1, 5)       5
  `dp[0][2]`   Activity 2 blocked         max(1, 2)       2
  `dp[0][3]`   No activity blocked     max(1, 2, 5)       5

## Transition Explained

The most important line is:

``` java
int candidate = points[day][activity]
              + dp[day - 1][activity];
```

It means: 1. Take the points for the chosen activity on the current day.
2. Add the best result from the previous day where that same activity is
blocked. 3. Keep the maximum candidate.

The three loops have these jobs:

  Loop         Purpose
  ------------ -------------------------------------
  `day`        Visits each day from 1 to N - 1
  `last`       Tries all 4 blocked-activity states
  `activity`   Tries all 3 possible activities

**Final answer:**

``` java
return dp[n - 1][3];
```

`last = 3` means no activity is blocked, so this gives the maximum
points possible through the final day.

**Complexity** - Time: `O(N x 4 x 3) = O(N)`. - Space: `O(N x 4) = O(N)`
for the DP array.

------------------------------------------------------------------------

# Dry Run: Tabulation

Input:

``` java
int[][] points = {
    {1, 2, 5},
    {3, 1, 1},
    {3, 3, 3}
};
```

### Day 0: Base Row

  State        Calculation      Value
  ------------ -------------- -------
  `dp[0][0]`   max(2, 5)            5
  `dp[0][1]`   max(1, 5)            5
  `dp[0][2]`   max(1, 2)            2
  `dp[0][3]`   max(1, 2, 5)         5

### Day 1

  State        Best valid choice     Value
  ------------ ------------------- -------
  `dp[1][0]`   Activity 1 or 2           6
  `dp[1][1]`   Activity 0 or 2           8
  `dp[1][2]`   Activity 0 or 1           8
  `dp[1][3]`   Any activity              8

### Day 2

  State        Best valid choice     Value
  ------------ ------------------- -------
  `dp[2][0]`   Activity 1 or 2          11
  `dp[2][1]`   Activity 0 or 2          11
  `dp[2][2]`   Activity 0 or 1          11
  `dp[2][3]`   Any activity             11

### Final DP Table

  Day       Last 0   Last 1   Last 2   Last 3
  ------- -------- -------- -------- --------
  Day 0          5        5        2        5
  Day 1          6        8        8        8
  Day 2         11       11       11       11

**Final answer:** `dp[2][3] = 11`.

------------------------------------------------------------------------

# Comparison of All Three Approaches

  Approach      Time Complexity   Auxiliary Space
  ------------- ----------------- ------------------------------
  Recursion     Exponential       `O(N)` recursion stack
  Memoization   `O(N x 4 x 3)`    `O(N x 4)` DP + `O(N)` stack
  Tabulation    `O(N x 4 x 3)`    `O(N x 4)` DP

Since the number of activities is fixed at 3, memoization and tabulation
both take linear time in the number of days.

------------------------------------------------------------------------

# Important Concepts to Remember

1.  **`day`**: The current day being solved.
2.  **`last`**: The activity that is not allowed on the current day.
3.  **`activity`**: The activity currently being considered.
4.  **`last = 3`**: A sentinel value meaning no activity is blocked.
5.  **`dp[day][last]`**: The maximum points possible up to the current
    day for that blocked-activity state.
6.  **`dp[day - 1][activity]`**: The previous day's best result when the
    activity selected today is blocked.

## DP Learning Pattern

For many Dynamic Programming problems, follow this order:

1.  **Recursion:** Identify the state, base case, choices, and answer.
2.  **Memoization:** Save answers for repeated states.
3.  **Tabulation:** Convert recursion into iterative DP.
4.  **Space Optimization:** Reduce stored states when only previous
    states are needed.

## Practice Link

[Code360 - Ninja's
Training](https://www.naukri.com/code360/problems/ninja-s-training_3621003)

------------------------------------------------------------------------

**Pattern:** Dynamic Programming \| 2D DP \| Multiple Choices \|
Activity Restriction
