# Combination-Sum
Combination Sum 
class Solution:
    def combinationSum2(self, c, t):
        c.sort()
        r = []
        def dfs(i, s, cur):
            if s == t:
                r.append(list(cur))
                return
            if s > t:
                return
            for j in range(i, len(c)):
                if j > i and c[j] == c[j-1]:
                    continue
                if s + c[j] > t:
                    break
                cur.append(c[j])
                dfs(j + 1, s + c[j], cur)
                cur.pop()
        dfs(0, 0, [])
        return r