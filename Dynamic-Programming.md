# 一维DP：
* [Jump Game](https://github.com/Neil-haha/Interview/wiki/Dynamic-Programming#jump-game)
* [Largest SubArray Sum](https://github.com/Neil-haha/Interview/wiki/Dynamic-Programming#largest-subarray-sum)
* [Dictionary Word](https://github.com/Neil-haha/Interview/wiki/Dynamic-Programming#dictionary-word)
* [Edit Distance](https://github.com/Neil-haha/Interview/wiki/Dynamic-Programming#edit-distance)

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
Time complexity: O(n)<br>
Space complexity: O(n) (can be optimized to O(1))
### Follow up:
#### 1. Start at 0, only right jump, minimum number of jumps to the end. Return -1 if you can't.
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
Time complexity: O(n^2)<br>
Space complexity: O(n)
#### 2. Start at 0, only right jump, minimum number of jumps to jump out of the array. Return -1 if you can't.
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
Time complexity: O(n^2)<br>
Space complexity: O(n)
#### 3. Start at arbitrary index, can left jump or right jump, minimum number of jumps to the right end. Return -1 if cant.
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
Time complexity: O(n)<br>
Space complexity:O(n)
## Largest SubArray Sum
Given an unsorted integer array, find the subarray that has the greatest sum. Return the sum.
````
public int largestSum(int[] array) {
  // Write your solution here.
  // dp[i] represents the maximum sum from 0-th to i-th(including i-th).
  
  int dp = array[0];
  int max = array[0];
  
  for(int i = 1; i < array.length; i++) {
    dp = array[i] + Math.max(dp, 0);
    max = Math.max(max, dp);
  }
  
  return max;
}
````
Time complexity: O(n)<br>
Space complexity:O(1)
### Follow up:
#### 1. How to find the start and end indices of the maximum subarray?
````
public int[] largestSum(int[] array) {
  // Write your solution here.
  // dp[i] represents the maximum sum from 0-th to i-th(including i-th).
  
  int dp = array[0];
  int max = array[0];
  int start = 0, end = 0;
  int sol_start = 0, sol_end = 0;
  
  for(int i = 1; i < array.length; i++) {
    if(dp >= 0) {
      dp += array[i];
    } else {
      dp = array[i];
      start = i;
      end = i;
    }
    
    if(max < dp) {
      max = dp;
      sol_start = start;
      sol_end = i;
    }
  }
  
  return new int[]{sol_start, sol_end};
}
````
Time complexity: O(n)<br>
Space complexity: O(1)
## Dictionary Word
Given a word and a dictionary, determine if it can be composed by concatenating words from the given dictionary.
````
public boolean canBreak(String input, String[] dict) {
  // dp[i] represents whether input.substring(0, i) can be composed by dictionary words
  Set<String> set = new HashSet<>();
  for(String s : dict) {
    set.add(s);
  }
  
  if(set.contains(input)) {
    return true;
  }
  
  boolean[] dp = new boolean[input.length() + 1];
  dp[0] = true;
  
  for(int i = 1; i <= input.length(); i++) {
    for(int k = 0; k <= i - 1; k++) {
      if(dp[k] && set.contains(input.substring(k, i))) {
        dp[i] = true;
        break;
      }
    }
  }
  
  return dp[input.length()];
}
````
Time complexity: O(n^3), because substring API is also O(n)<br>
Space complexity: O(n)
## Edit Distance
Given two strings of alphanumeric characters, determine the minimum number of Replace, Delete, and Insert operations needed to transform one string into the other.
````
public int editDistance(String one, String two) {
  // dp[i][j] represents the minimum number of operations needed to transform one.substring(0, i) to two.substring(0, j)
  // dp[i][j] = dp[i - 1][j - 1], one[i] == two[j]
  //            dp[i - 1][j - 1] + 1 or dp[i][j - 1] + 1 or dp[i - 1][j], one[i] != two[j]
  //                  replace               insert             delete
  int[][] dp = new int[one.length() + 1][two.length() + 1];
  
  for(int i = 0; i <= one.length(); i++) {
    for(int j = 0; j <= two.length(); j++) {
      if(i == 0) {
        dp[i][j] = j;
      } else if (j == 0) {
        dp[i][j] = i;
      } else {
        if(one.charAt(i - 1) == two.charAt(j - 1)) {
          dp[i][j] = dp[i - 1][j - 1];
        } else {
          dp[i][j] = Math.min(dp[i - 1][j - 1] + 1, Math.min(dp[i][j - 1] + 1, dp[i - 1][j] + 1));
        }
      }
    }
  }
  
  return dp[one.length()][two.length()];
}
````
Time complexity: O(m * n) <br>
Space complexity: O(m * n)