# Maximum Subarray

## Problem Information
- **Platform:** Leetcode
- **Difficulty:** Medium
- **URL:** https://leetcode.com/problems/maximum-subarray/submissions/2213275080/
- **Date:** 2026-12-09

## Solution

```java
class Solution {
    public int maxSubArray(int[] nums) {
        if(nums.length==0) return 0;
        if(nums.length==1) return nums[0];
        int sum=nums[0];
        int max=nums[0];
        for(int c=1; c<nums.length; c++){
            sum=Math.max(nums[c], sum+nums[c]);
            max=Math.max(sum, max);
        }
        return max;
    }
}
```

---
*Generated automatically by LeetFeedback Extension*
