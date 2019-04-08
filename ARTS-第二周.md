## ARTS 第一周

> ### 每周完成一个ARTS： 每周至少做一个 leetcode 的算法题、阅读并点评至少一篇英文技术文章、学习至少一个技术技巧、分享一篇有观点和思考的技术文章。（也就是 Algorithm、Review、Tip、Share 简称ARTS）  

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


## Review
### [A Study List for Java Developers](https://medium.com/@jianbao.tao/a-study-list-for-java-developers-56a3f35527a5)
作者从自己的工作实践出发，推荐了JAVA开发者应该学习和关注的领域和方向，简单总结下，详情可看原文。
1. 整洁的代码：在此作者推荐了 _Clean Code_ 和 _Effective Java_ 两本书，而且作者分享了自己训练的方式，那就是通过 _LeetCode_
2. JDK官方文档：尤其重点推荐了几个重要的部分，如泛型、JavaBeans等
3. Gradle构建工具
4. Jetty
5. Hadoop
6. Java EE
7. Spring
8. Zookeeper
9. 定位问题的能力：可以先学习怎么在 _Stack Overflow_ 上提问题

从中可以看出作者一方面非常重视基础的能力，另一方面对技术的发展特别是大数据和分布式等的重视程度。作为一个开发小白，以上的每一条也都可以作为自己深耕的方向。  

### [Why Do Arrays Start With Index 0?](https://medium.com/@albertkoz/why-does-array-start-with-index-0-65ffc07cbce8)
另外分享一个有趣的小知识点，关于为什么数组下标从0开始的问题，可以点开原文看下。

## Tip
分享一个工作中遇到的关于MySql的Group By语句的一个小坑。  

就是某天发现有一段在开发环境运行良好的sql语句到了测试环境突然不能运行了，看了报错的原因，里面有“this is incompatible with sql_mode=only_full_group_by”的字样，百度之后，发现是mysql在5.7版本之后，都默认了sql_model=only_full_group_by，而这种模式
的要求就是SELECT后面接的列必须被GROUP BY后面接的列所包含，否则就是不合法的。而开发环境用的是5.7之前的版本，所以没问题。 

针对这个问题，网上的解决办法都是直接修改sql_model，但是我们的测试环境不能随便改参数，所以这个方法不适合。最后的办法就是改sql语句，
在满足这个要求的基础上，又达到业务的需求。

谨在此记录一下，后续group by使用时注意。

## Share
### [JAVA深入研究——Method的Invoke方法。](https://www.cnblogs.com/onlywujun/p/3519037.html)

虽从事开发有一段时间了，但对并发编程仍然是有点模糊，更不要说其底层实现。最近工作中正好有需要用到ConcurrentHashMap，然后发现这篇
博文介绍得比较条理清晰和通俗易懂，虽然不能通过这篇博文就透彻理解ConcurrentHashMap的底层实现，但大致的原理是懂了的。借此机会分享
出来，也算给自己mark一下，后续有需要再来翻看。

