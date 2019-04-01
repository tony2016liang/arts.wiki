## ARTS 第一周

> ### 每周完成一个ARTS： 每周至少做一个 leetcode 的算法题、阅读并点评至少一篇英文技术文章、学习至少一个技术技巧、分享一篇有观点和思考的技术文章。（也就是 Algorithm、Review、Tip、Share 简称ARTS）

</br>
## Algorithm
### [LeetCode - 1.Two Sum](https://leetcode.com/problems/two-sum/)
给定一个int类型的数组和一个target目标值，返回2个索引值，这两个索引值所代表的该数组中的两个值的和等于target值。默认只有唯一解。
例如：
给定数组 nums = [2, 7, 11, 15], 给定目标值target = 9,
由于 nums[0] + nums[1] = 2 + 7 = 9,
所以返回 [0, 1].

### 解题
思路：由于默认只有唯一解，且是两数的和等于目标值，所以不用考虑得很复杂。前面加了对数组长度的判断，后面用了2层for循环，感觉应该还有更好的方法，暂时没深究

```
class Solution {
    public int[] twoSum(int[] nums, int target) {
        if(nums.length == 0) {
            return null;
        }
        
        if(nums.length == 1) {
            if(nums[0] == target) {
                return nums;
            } else {
                return null;
            }
        }
        
        int[] result = new int[2];
        for(int i=0; i < nums.length; i++) {
            for(int j = i+1; j < nums.length; j++) {
                if(nums[i] + nums[j] == target) {
                    result[0] = i;
                    result[1] = j;
                    break;
                }
            }
        }
        
        return result;
    }
    
}
```

</br>
## Review

</br>
## Tip

</br>
## Share


