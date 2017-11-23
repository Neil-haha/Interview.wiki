* [Jump Game](https://github.com/Neil-haha/Interview/wiki/Dynamic-Programming-之-一维DP#jump-game)
* [Longest Consecutive 1s](https://github.com/Neil-haha/Interview/wiki/Dynamic-Programming-之-一维DP#longest-consecutive-1s)
* [Largest SubArray Sum](https://github.com/Neil-haha/Interview/wiki/Dynamic-Programming-之-一维DP#largest-subarray-sum)
* [Dictionary Word](https://github.com/Neil-haha/Interview/wiki/Dynamic-Programming-之-一维DP#dictionary-word)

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
## Longest Consecutive 1s
Given an array containing only 0s and 1s, find the length of the longest subarray of consecutive 1s.
````
public int longest(int[] array) {
  if(array.length == 0) {
    return 0;
  }
  
  int dp = array[0];
  int max = array[0];
  
  for(int i = 1; i < array.length; i++) {
    dp = (array[i] == 1 ? dp + 1 : 0);
    max = Math.max(dp, max);
  }
  
  return max;
}
````
Time complexity: O(n) <br>
Space complexity: O(1)
### Follow up:
#### 1. Given a matrix that contains only 1s and 0s, find the largest cross which contains only 1s, with the same arm lengths and the four arms joining at the central point. Return the arm length of the largest cross.
* Four way consecutive 1s
````
public int largest(int[][] matrix) {
  int n = matrix.length;
  if(n == 0) {
    return 0;
  }
  int m = matrix[0].length;
  if(m == 0) {
    return 0;
  }
  
  int[][] leftToright = new int[n][m];
  int[][] rightToleft = new int[n][m];
  int[][] topTobottom = new int[n][m];
  int[][] bottomTotop = new int[n][m];
  int max = 0;
  
  for(int i = 0; i < n; i++) {
    for(int j = 0; j < m; j++) {
      if(j == 0) {
        leftToright[i][j] = matrix[i][j];
      } else {
        leftToright[i][j] = (matrix[i][j] == 1 ? leftToright[i][j - 1] + 1 : 0); 
      }
      if(i == 0) {
        topTobottom[i][j] = matrix[i][j];
      } else {
        topTobottom[i][j] = (matrix[i][j] == 1 ? topTobottom[i - 1][j] + 1 : 0);
      }
    }
  }
  
  for(int i = n - 1; i >= 0; i--) {
    for(int j = m - 1; j >= 0; j--) {
      if(j == m - 1) {
        rightToleft[i][j] = matrix[i][j];
      } else {
        rightToleft[i][j] = (matrix[i][j] == 1 ? rightToleft[i][j + 1] + 1 : 0); 
      }
      if(i == n - 1) {
        bottomTotop[i][j] = matrix[i][j];
      } else {
        bottomTotop[i][j] = (matrix[i][j] == 1 ? bottomTotop[i + 1][j] + 1 : 0);
      }
      
      int tmp1 = Math.min(leftToright[i][j], rightToleft[i][j]);
      int tmp2 = Math.min(topTobottom[i][j], bottomTotop[i][j]);
      max = Math.max(max, Math.min(tmp1, tmp2));
    }
  }
  
  return max;
}
````
Time complexity: O(n * m) <br>
Space complexity: O(n * m)
#### 2. Given a matrix that contains only 1s and 0s, find the largest X shape which contains only 1s, with the same arm lengths and the four arms joining at the central point. Return the arm length of the largest X shape.
* Similar to the previous follow-up, just using the relationship of diagnol and revDiagonal.
````
public int largest(int[][] matrix) {
  int n = matrix.length;
  if(n == 0) {
    return 0;
  }
  int m = matrix[0].length;
  if(m == 0) {
    return 0;
  }
  
  int[][] leftToright = new int[n][m];
  int[][] rightToleft = new int[n][m];
  int[][] topTobottom = new int[n][m];
  int[][] bottomTotop = new int[n][m];
  int max = 0;
  
  for(int i = 0; i < n; i++) {
    for(int j = 0; j < m; j++) {
      if(i == 0 || j == 0) {
        topTobottom[i][j] = matrix[i][j];
      } else {
        topTobottom[i][j] = (matrix[i][j] == 1 ? topTobottom[i - 1][j - 1] + 1 : 0);
      }
      
      if(i == 0 || j == m - 1) {
        rightToleft[i][j] = matrix[i][j];
      } else {
        rightToleft[i][j] = (matrix[i][j] == 1 ? rightToleft[i - 1][j + 1] + 1 : 0); 
      }
    }
  }
  
  for(int i = n - 1; i >= 0; i--) {
    for(int j = m - 1; j >= 0; j--) {
      if(i == n - 1 || j == 0) {
        leftToright[i][j] = matrix[i][j];
      } else {
        leftToright[i][j] = (matrix[i][j] == 1 ? leftToright[i + 1][j - 1] + 1 : 0); 
      }
      
      if(i == n - 1 || j == m - 1) {
        bottomTotop[i][j] = matrix[i][j];
      } else {
        bottomTotop[i][j] = (matrix[i][j] == 1 ? bottomTotop[i + 1][j + 1] + 1 : 0);
      }
      int tmp1 = Math.min(leftToright[i][j], rightToleft[i][j]);
      int tmp2 = Math.min(topTobottom[i][j], bottomTotop[i][j]);
      max = Math.max(max, Math.min(tmp1, tmp2));
    }
  }
  
  return max;
}
````
Time complexity: O(n * m) <br>
Space complexity: O(n * m)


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