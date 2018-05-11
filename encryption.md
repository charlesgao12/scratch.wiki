2. 同余公式

设c是a除以m的余，即c=a-k*m，也可用同余表达式a≡c (mod m)表示，则可以证明：

    2.1 同余性质1：

    对任意整数b

    ab≡bc (mod m) -----------(1)

    证明：

        c=a mod m <=> a = km +c

        =>ab = k*b*m+bc => ab mod m = (k*b*m + bc)mod m = bc mod m

    (1)式等价于：ab mod m =b* (a mod m) mod m，这非常适合递归计算。

