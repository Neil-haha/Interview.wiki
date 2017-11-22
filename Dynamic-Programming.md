# 一维DP：
* [Jump Game](https://github.com/Neil-haha/Interview/wiki/Dynamic-Programming#jump-game)
* [Largest SubArray Sum](https://github.com/Neil-haha/Interview/wiki/Dynamic-Programming#largest-subarray-sum)

## Jump Game:
Given an array A of non-negative integers, you are initially positioned at index 0 of the array. A[i] means the maximum jump distance from that position (you can only jump towards the end of the array). Determine if you are able to reach the last index.
````
public boolean canJump(int[] array) {
  // dp[i] represents the reachable farthest position
  // dp[i] = MAX(dp[i - 1], i + array[i])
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
#### 1. Start at 0, only right jump, minimum number of jumps to the end. Return -1 if you can't.
Time complexity: O(n^2), Space complexity: O(n)
````
public int minJump(int[] array) {
  // dp[i] represents the minimum number of jumps need from i-th position to the end
  // dp[i] = 1 + MIN(dp[j]), j > i && j is reachable from i by one jump
  
  int[] dp = new int[array.length];
  dp[array.length - 1] = 0;
    
  for(int i = array.length - 2; i >= 0; i--) {
    dp[i] = Integer.MAX_VALUE;
    for(int j = 1; i + j < array.length && j <= array[i] ; j++) {
      if(dp[i + j] != Integer.MAX_VALUE) {
        dp[i] = Math.min(dp[i], dp[i + j] + 1);
      }
    }
  }
    
  return dp[0] == Integer.MAX_VALUE ? -1 : dp[0];
}
````
#### 2. Start at 0, only right jump, minimum number of jumps to jump out of the array. Return -1 if you can't.
Time complexity: O(n^2), Space complexity: O(n)
````
public int minJump(int[] array) {
  // dp[i] represents the minimum number of jumps needed from i-th position to out of the array. 
  // dp[i] = 1 + MIN(dp[j]), j > i && j is reachable from i by only one jump
  
  int[] dp = new int[array.length + 1];
  dp[array.length] = 0;
  
  for(int i = array.length - 1; i >= 0; i--) {
    dp[i] = Integer.MAX_VALUE;
    for(int j = 1; j + i <= array.length && j <= array[i]; j++) {
      if(dp[i + j] != Integer.MAX_VALUE) {
        dp[i] = Math.min(dp[i], dp[i + j] + 1);
      }
    }
  }
  
  return dp[0] == Integer.MAX_VALUE ? -1 : dp[0];
}
````
#### 3. Start at arbitrary index, can left jump or right jump, minimum number of jumps to the right end. Return -1 if cant.
Time complexity: O(n), Space complexity:O(n)
````
public int minJump(int[] array, int index) {
  if(index == array.length - 1) {
    return 0;
  }
  
  Deque<Integer> queue = new LinkedList<>();
  boolean[] visited = new boolean[array.length];
  queue.add(index);
  visited[index] = true;
  
  int step = 1;
  while(!queue.isEmpty()) {
    int size = queue.size();
    while(size-- > 0) {
      Integer curPos = queue.pollFirst();
      for(int i = curPos + array[curPos]; i >= curPos - array[curPos]; i--) {
        if(i >= array.length - 1) {
          return step;
        }
        if(i >= 0 && !visited[i]) {
          queue.offerLast(i);
          visited[i] = true;
        }
      }
    }
    step++;
  }
  
  return -1;
}
````
## Largest SubArray Sum
