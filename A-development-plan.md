4.8 A development plan 开发计划

A development plan is a process for writing programs. The process we used in this case study is “encapsulation and generalization”. The steps of this process are:
开发计划是写程序的一系列过程。我们本章所用的就是『封装-泛化』的模式。这一过程的步骤如下：
Start by writing a small program with no function definitions.
开始写一个特别小的程序，没有函数定义。
Once you get the program working, identify a coherent piece of it, encapsulate the piece in a function and give it a name.
一旦有你的程序能用了，确定一下实现功能的这部分有练习的语句，封装成函数，并命名一下。
Generalize the function by adding appropriate parameters.
通过逐步给这个函数增加参数的方式来泛化。
Repeat steps 1–3 until you have a set of working functions. Copy and paste working code to avoid retyping (and re-debugging).
重复1-3步骤，一直到你有了一系列能工作的函数为止。把函数复制粘贴出来，避免重复输入或者修改了。
Look for opportunities to improve the program by refactoring. For example, if you have similar code in several places, consider factoring it into an appropriately general function.
看看是不是有通过重构来改进函数的可能。比如，假设你在一些地方看到了相似的代码，就可以把这部分代码做成一个函数。
This process has some drawbacks—we will see alternatives later—but it can be useful if you don’t know ahead of time how to divide the program into functions. This approach lets you design as you go along.
这个模式有一些缺点，我们后续会看到一些替代的方式，但这个模式是很有用的，尤其对耐饿实现不值得怎么去把程序分成多个函数的情况。