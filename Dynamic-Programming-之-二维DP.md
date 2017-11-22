* [Edit Distance](https://github.com/Neil-haha/Interview/wiki/Dynamic-Programming-%E4%B9%8B-%E4%BA%8C%E7%BB%B4DP#edit-distance)

# Edit Distance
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