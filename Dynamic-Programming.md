# 一维DP：


## Jump Game:
Given an array A of non-negative integers, you are initially positioned at index 0 of the array. A[i] means the maximum jump distance from that position (you can only jump towards the end of the array). Determine if you are able to reach the last index.
````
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
````
Time complexity: O(n), Space complexity: O(n) (can be optimized to O(1))
### Follow up:
#### 1. Can you return the minimum number of jumps?
Time complexity: O(n^2), Space complexity: O(n)
````
public int minJump(int[] array) {
  // dp[i] represents the minimum number of jumps need from i-th position to the end
  int[] dp = new int[array.length];
  dp[array.length - 1] = 0;
    
  for(int i = array.length - 2; i >= 0; i--) {
    dp[i] = Integer.MAX_VALUE;
    for(int j = i + 1; j < array.length && j - i <= array[i] ; j++) {
      if(dp[j] != Integer.MAX_VALUE) {
        dp[i] = Math.min(dp[i], dp[j] + 1);
      }
    }
  }
    
  return dp[0] == Integer.MAX_VALUE ? -1 : dp[0];
}
````
#### 