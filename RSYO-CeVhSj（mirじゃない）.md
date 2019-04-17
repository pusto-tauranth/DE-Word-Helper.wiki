# 20190417 Single Number

## 法一：位异

最骚法通通按位异或，盖：

- 等者は位异すりゃ零。
- 按位な 和と或と异或と が 交换律。

```cpp
class Solution {
public:
    int singleNumber(vector<int>& nums) {
        int res = 0;
        for(auto num : nums) res ^= num;
        return res;
    }
};
```

## 法二：数学

互异者相加之二倍，减去，原数组，得，落单数。2*(a+b+c)-(2a+2b+c)=c

```py
class Solution(object):
    def singleNumber(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        return 2*sum(set(nums))-sum(nums)
```


