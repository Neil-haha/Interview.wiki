# 一维DP：


## Jump Game:
Given an array A of non-negative integers, you are initially positioned at index 0 of the array. A[i] means the maximum jump distance from that position (you can only jump towards the end of the array). Determine if you are able to reach the last index.
````public class Solution {
  public boolean canJump(int[] array) {
    // dp[i] represents the reachable farthest position
    // int array can be optimized to an int var, Space O(n) -> O(1)
    int[] dp = new int[array.length];
    dp[0] = array[0];
    
    for(int i = 1; i < array.length; i++) {
      if(dp[i - 1] < i) {
        return false;
      } else {
        dp[i] = Math.max(dp[i - 1], array[i] + i);
      }
    }
    
    return true;
  }
}
````
### Follow up:
1. Can you return minimum number of jumps?


