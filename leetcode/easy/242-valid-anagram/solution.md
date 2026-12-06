# Valid Anagram

## Problem Information
- **Platform:** Leetcode
- **Difficulty:** Easy
- **URL:** https://leetcode.com/problems/valid-anagram/submissions/2210587821/
- **Date:** 2026-12-06

## Solution

```java
class Solution {
    public boolean isAnagram(String s, String t) {
       int sLen=s.length();
       int tLen=t.length();
       if(sLen!=tLen) return false;
       int[] sCount=new int[26];
       int[] tCount=new int[26];
       for(int i=0; i<Math.max(sLen,tLen); i++){
        if(i<sLen) sCount[s.charAt(i)-'a']++;
        if(i<tLen) tCount[t.charAt(i)-'a']++;
       }
       for(int i=0; i<26; i++) if(sCount[i]!=tCount[i]) return false;
       return true;
    }
}
```

---
*Generated automatically by LeetFeedback Extension*
