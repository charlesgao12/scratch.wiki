3.11 Why functions? 为啥要用函数？

It may not be clear why it is worth the trouble to divide a program into functions. There are several reasons:
为什么要费这么多力气来把程序划分成一个个函数呢？这么麻烦值得么？原因如下：
Creating a new function gives you an opportunity to name a group of statements, which makes your program easier to read and debug.
创建一个新的函数，你就可以把一组语句用一个名字来命名，这样你的程序读起来就清晰多了，后期维护调试也方便。
Functions can make a program smaller by eliminating repetitive code. Later, if you make a change, you only have to make it in one place.
函数的出现能够避免代码冗余，程序内的一些重复的内容就会简化了，变得更小巧。而且在后期进行修改的时候，你只要改函数中的一处地方就可以了，很方便。
Dividing a long program into functions allows you to debug the parts one at a time and then assemble them into a working whole.
把长的程序切分成一个个函数，你就可以一步步来debug调试，每次只应对一小部分就可以，然后把它们组合起来就可以用了。
Well-designed functions are often useful for many programs. Once you write and debug one, you can reuse it.
精细设计的函数会对很多程序都有用处。一旦你写好了并且除了错，这种函数代码可以再利用。