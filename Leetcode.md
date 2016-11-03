## Hashtable
1. Find the Difference   
```
class Solution(object):
    def findTheDifference(self, s, t):
        """
        :type s: str
        :type t: str
        :rtype: str
        """
        map={}
        for char in s:
            if map.has_key(char):
                map[char]+=1
            else:
                map[char]=1
        for char in t:
            if map.has_key(char)==False:
                return char
            else:
                map[char]-=1
                if map[char]<0:
                    return char
```
思路: 先将第一个字符串存成<char,count>的dict。遍历第二个map时依次－1.一旦<0，则为多出来的char