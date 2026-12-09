# Contains Duplicate

## Problem Information
- **Platform:** Leetcode
- **Difficulty:** Easy
- **URL:** https://leetcode.com/problems/contains-duplicate/submissions/2213264756/
- **Date:** 2026-12-09

## Solution

```java
class Solution {
    public boolean containsDuplicate(int[] nums) {
        Set<Integer> s = new HashSet<>();
        for(int i: nums) if(s.add(i)==false) return true;
        return false;
    }
}
```

---
*Generated automatically by LeetFeedback Extension*
