class Solution:
    def searchInsert(self, nums, target):
        """
        :type nums: List[int]
        :type target: int
        :rtype: int
        """
        i = 0
        while i < (len(nums)):
            if nums[i] == target:
                return i
            else:
                i = i + 1
        if i == len(nums):
            nums.append(target)
            nums.sort()
            return nums.index(target)