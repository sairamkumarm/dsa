# Longest Substring Without Repeating Characters

## Problem Information
- **Platform:** Leetcode
- **Difficulty:** Medium
- **URL:** https://leetcode.com/problems/longest-substring-without-repeating-characters/submissions/2210258339/
- **Date:** 2026-12-05

## Solution

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int[] l= new int[128];
        int rep=0;
        int e=0;
        int len=0;
        for(int i=0; i<s.length(); i++){
            if(++l[s.charAt(i)] > 1) rep++;
            while(rep>0){
                if(--l[s.charAt(e++)] >= 1) rep--;
            }
            len=Math.max(len, i-e+1);
        }
        return len;
    }
}
```

---
*Generated automatically by LeetFeedback Extension*
