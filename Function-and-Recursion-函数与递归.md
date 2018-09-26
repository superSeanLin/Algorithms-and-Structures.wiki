### Marks for Function 函数的渐进记号
1. Θ记号：渐进紧确界, 表示同一数量级。

   f(n) = Θ(g(n)) ====> 0 ≤ a * g(n) ≤ f(n) ≤ b * g(n)
2. O记号：渐进上界（upper bound），表示数量级上的小于等于。

   f(n) = O(g(n)) ====> 0 ≤ f(n) ≤ a * g(n)
3. o记号：非渐进紧确的上界，表示数量级上的小于。

   f(n) = o(g(n)) ====> 0 ≤ f(n) < a * g(n)
4. Ω记号：渐进下界（lower bound），表示数量级上的大于等于。

   f(n) = Ω(g(n)) ====> 0 ≤ a * g(n) ≤ f(n)
5. ω记号：非渐进紧确的下界，表示数量级上的大于。

   f(n) = ω(g(n)) ====> 0 ≤ a * g(n) < f(n)

### Solve Recursion I 用代入法求解递归式
1. 猜测解的形式
2. 用数学归纳法(Induction)求出解中的常数，并证明解的正确。
Example：T(n) = 2 * T(n/2) + n
    1. First of all, guess T(n) = O(n * lg(n)). We need to prove this guess is rational.
    2. Suppose T(n/2) ≤ c * (n/2) * lg(n/2). 
       Then T(n) = 2 * T(n/2) + n
                 ≤ 2 * (c * (n/2) * lg(n/2)) + n
                 = c * n * lg(n/2) + n
                 = c * n * (lg(n) - lg(2)) + n
                 = c * n * lg(n) - c * n * lg(2) + n
                 = c * n * lg(n) - c * n + n
                 ≤ c * n * lg(n). Done.
    3. 需注意应将归纳证明的基本情况(n = 2 and n = 3)与递归式的基本情况(n = 1)区别开来，因为边界条件T(1) = 1不满足递归式。

### Solve Recursion II 用递归树法求解递归式
当猜测变得困难的时候，可以用画递归树的方法来产生一个好的猜测。
Example: T(n) = 3T(n/4) + Θ(n^2) ===> 形成一系列等价的递归树 ===> 求递归树所有层次的代价和(这里用到等比数列的求和) ===> 
         T(n) = O(n^2)。得到猜测之后用代入法证明正确。 具体过程见算法导论p89。
Tips: 当T(n) = aT(n/b) + f(n)时，递归树的高度是h = log_{b}(n) + 1.

### Solve Recursion III 用主方法求解递归式
可以使用主方法(Master Theorem)求解一些特殊的递归式。
注意到T(n) = aT(n/b) + f(n)；比较f(n)与O(n^(log_{b}(a)))。如果任意一边大，取大的为递归的解；如果一样大，解为任意一边乘上因子lg(n)。