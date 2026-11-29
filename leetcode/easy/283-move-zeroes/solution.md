# Move Zeroes

## Problem Information
- **Platform:** Leetcode
- **Difficulty:** Easy
- **URL:** https://leetcode.com/problems/move-zeroes/submissions/2205923391/
- **Date:** 2026-11-29

## Solution

```java
class Solution {
    public void moveZeroes(int[] nums) {
        int len=0;
        int i=0;
        while(i<nums.length){
            if(nums[i]==0){
                len++;
            }
            else{
                int t=nums[i-len];
                nums[i-len]=nums[i];
                nums[i]=t;
            }
            i++;
        }

    }
}
```

---
*Generated automatically by LeetFeedback Extension*
