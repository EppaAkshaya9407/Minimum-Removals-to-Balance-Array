# Minimum-Removals-to-Balance-Array
class Solution:
    def minRemoval(self, nums: List[int], k: int) -> int:
        nums.sort()
        n=len(nums)
        j=0
        i=0
        m=0
        while j<n:
            if nums[j]<=k*nums[i]:
                m=max(m,j-i+1)
                j+=1
            else:
                i+=1
        r=n-m
        return r
