class Solution:
    def reverse(self, x):
        """
        :type x: int
        :rtype: int
        """
        #if abs(x) > 2**31-1 or x == 0:
            #return 0
        #else:
        a = str(abs(x))
        b = a[::-1] #sting has no function of string.reverse()
            #if b[0] == 0:
                #b.pop(0) int()可以把前面的0去除掉
        if int(b) > 2**31-1:
            return 0
        else:
            if x < 0:
                return -int(b)
            else:
                return int(b)