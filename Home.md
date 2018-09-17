Welcome to the hahaha wiki!
class Solution:
    def twoSum(self, nums, target):
        """
        :type nums: List[int]
        :type target: int
        :rtype: List[int]
        """
        i = 0
        while i < len(nums):
            a = nums[i]
            for x in nums[i + 1:]:
                if x + a == target:
                    return [i, i + 1 + nums[i + 1:].index(x)]
            i = i + 1