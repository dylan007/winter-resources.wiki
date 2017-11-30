# Time Complexities
You're trying to solve a problem. You think of an algorithm. You code it. But hold on a second. Is this algorithm worth implementing? Will this algorithm solve the problem efficiently? This is where Time complexities are useful. They help us decide whether certain algorithms can solve the problem within the required time and space constraints.

Let's look at an example code, 
```cpp
int func(int n)
{
    int sum=0;              //line 1
    for(int i=0;i<n;i++)    //line 2
        sum += i;           //line 3
    return sum;             //line 4
}
```
Let us now compute the number of times a statement is executed for each call of the function.
    
Line 1 and Line 4 are single statements and hence execute in one unit of time each.    

Line 2 has a ```for``` loop which executes two statements, a check statement and an increment statement. The check statement runs exactly **n+1** times(It stops once the condition is false). The increment statement runs for exactly **n** times. This line contributes **2n + 1** to the total runtime.   

Line 3 has two operations, addition an assignment. Each of these operations takes 1 unit time each. Since the loop runs **n** times, this line contributes **2n** to the total runtime.

So, the total runtime can be written as a function of the input size **n**. The function would be 

<a href="http://www.codecogs.com/eqnedit.php?latex=f(n)&space;=&space;4n&plus;3" target="_blank"><img src="http://latex.codecogs.com/gif.latex?f(n)&space;=&space;4n&plus;3" title="f(n) = 4n+3" /></a>

We can see that the function is linear with respect to the input size (n). 