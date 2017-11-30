# Time Complexities
You're trying to solve a problem. You think of an algorithm. You code it. But hold on a second. Is this algorithm worth implementing? Will this algorithm solve the problem efficiently? This is where Time complexities are useful. They help us decide whether certain algorithms can solve the problem within the required time and space constraints.
Time Complexity is one of the most important features of comparison in the world of Algorithms.

For example consider two different sorting algorithms, insertion and counting sort. [Insertion sort](https://en.wikipedia.org/wiki/Insertion_sort) has a time complexity of O(N^2) or quadratic time and [Counting sort](https://en.wikipedia.org/wiki/Counting_sort) has a time complexity of O(N) or linear time. This is how we determine Counting sort to be more efficient than Insertion sort. We will get into Big O later in this tutorial. 

## Simple Analysis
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

Line 2 has a ```for``` loop which executes two statements, a check statement and an increment statement. The check statement runs exactly ``n+1`` times (It stops once the condition is false). The increment statement runs for exactly ``n`` times. This line contributes ``2n + 1`` to the total runtime.   

Line 3 has two operations, addition an assignment. Each of these operations takes 1 unit time each. Since the loop runs ``n`` times, this line contributes ``2n`` to the total runtime.

So, the total runtime can be written as a function of the input size ``n``. The function would be 

<a href="http://www.codecogs.com/eqnedit.php?latex=f(n)&space;=&space;4n&plus;3" target="_blank"><img src="http://latex.codecogs.com/gif.latex?f(n)&space;=&space;4n&plus;3" title="f(n) = 4n+3" /></a>

We can see that the function is linear with respect to the input size ```n```. 

# Asymptotic Notations

Let us dive into the different notations used for Algorithmic Complexities. There are three important notations we will look into.

## Big Omega 
&#937;-notation provides an _**asymptotic lower bound**_. For a given function g(n), we denote &#937;(g(n)) the set of functions


<img src="http://latex.codecogs.com/gif.latex?\Omega(g(n))&space;=&space;\{&space;f(n)&space;:&space;\text{there&space;exist&space;positive&space;constants&space;c&space;and&space;k&space;such&space;that&space;}&space;0&space;\leq&space;cg(n)&space;\leq&space;f(n)&space;\text{&space;for&space;all&space;}&space;n&space;\geq&space;k&space;\}" title="\Omega(g(n)) = \{ f(n) : \text{there exist positive constants c and k such that } 0 \leq cg(n) \leq f(n) \text{ for all } n \geq k \}" />    

![Big Omega](http://www.includehelp.com/data-structure-tutorial/images/figure2.gif)

>In summary &#937;(N) means it takes at least N steps.


## Big Theta
&#920;-notation provides an _**asymptotic tight bound**_. For a given function g(n), we denote &#920;(g(n)) the set of functions

<img src="http://latex.codecogs.com/gif.latex?\Theta(g(n))&space;=&space;\{&space;f(n)&space;:&space;\text{there&space;exist&space;positive&space;constants&space;}&space;c_{1},c_{2}&space;\text{&space;and&space;}&space;n_{0}&space;\text{&space;such&space;that&space;}&space;0&space;\leq&space;c_{1}g(n)&space;\leq&space;f(n)&space;\leq&space;c_{2}g(n)\text{&space;for&space;all&space;}&space;n&space;\geq&space;n_{0}&space;\}" title="\Theta(g(n)) = \{ f(n) : \text{there exist positive constants } c_{1},c_{2} \text{ and } n_{0} \text{ such that } 0 \leq c_{1}g(n) \leq f(n) \leq c_{2}g(n)\text{ for all } n \geq n_{0} \}" />    

![Big Theta](https://i.stack.imgur.com/4U2AF.gif)

>In summary &#920;(N) means it takes at least N steps and at most N steps.

## Big O
&#927;-notation provides an _**asymptotic upper bound**_. For a given function g(n), we denote &#927;(g(n)) the set of functions

<img src="http://latex.codecogs.com/gif.latex?O(g(n))&space;=&space;\{&space;f(n)&space;:&space;\text{there&space;exist&space;positive&space;constants&space;}&space;c&space;\text{&space;and&space;}&space;n_{0}&space;\text{&space;such&space;that&space;}&space;0&space;\leq&space;f(n)&space;\leq&space;cg(n)\text{&space;for&space;all&space;}&space;n&space;\geq&space;n_{0}&space;\}" title="O(g(n)) = \{ f(n) : \text{there exist positive constants } c \text{ and } n_{0} \text{ such that } 0 \leq f(n) \leq cg(n)\text{ for all } n \geq n_{0} \}" />

![Big O](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAAlDAAAAJGJiNmI2MTM4LWEyMGEtNDJhZS1hNjc2LWQ5NGNkYjIwNTkxMg.jpg)

>In summary &#927;(N) means it takes at most N steps.
>**In general we use the Big O notation for analyzing algorithms because it gives us an upper bound, and we are mostly concerned with the worst case scenarios.** 


Let's look an example code. Consider that this code contains three different blocks which run sequentially , one after the other.
```
block 1 // runs in linear time
block 2 // runs in quadratic time
block 3 // runs in constant time
``` 
Now to calculate the overall time complexity of the above block of code, we can write the time function as the sum of runtimes of the individual blocks of code. That function would look like,

![](http://latex2png.com/output//latex_626df39049f070c339b6d11d3838473b.png)

This can be expanded as,

![](http://latex2png.com/output//latex_684e4f74bc6b41f0b2b7af3359992a39.png)

Since the Big O complexity gives us an upper bound, we can reduce that to,

![](http://latex2png.com/output//latex_d3b7ace5a4ea00de878dde4b34fc3e8f.png)

This equation ultimately boils down to   

![](http://latex2png.com/output//latex_5e1754d7f49e0b609f4a275b80c1a99a.png)

# Common Complexities
We will now look into some of the most common complexities.
## Constant Time or &#927;(1)
This is when the algorithm runs in constant time ,i.e, doesn't depend on the size of the input. For example,
```cpp
int start = 10;
int end = 20;
int mid;
mid = (start + end)/2;
```

## Linear Time or &#927;(N)
This is when the runtime of the algorithm grows linearly with the size of the input. For example,
```cpp
for(int i=0;i<n;i++)
    cout << i << endl;
```

## Quadratic Time or &#927;(N<sup>2</sup>)
This is when the algorithm runs in constant time ,i.e, doesn't depend on the size of the input. For example,
```cpp
for(int i=0;i<n;i++)
{
    for(int j=0;j<n;j++)
        cout << i+j << endl;
}
```

## Logarithmic Time or &#927;(log N)
This is when the algorithm breaks down into two subproblems. For example, the binary search algorithm follows &#927;(log N) complexity.
```cpp
int binsearch(int arr[],int low,int mid)
{
    int mid = (low + high)/2;
    if(item == arr[mid])
        return mid;
    if(item > arr[mid])
        return binsearch(arr,mid+1,high);
    return binsearch(arr,low,mid-1);
}
``` 
> The logarithm is base 2, i.e, log<sub>2</sub>N



# Comparison between standard complexities


![Common Time complexities](https://cdn-images-1.medium.com/max/1682/1*HwLR-DKk0lYNEMpkH475kg.png)

___

# Further Reading
1. Chapter 1,3 of Introduction to Algorithms, Second Edition, by Thomas Cormen, Charles Leiserson, Ronald Rivest, Clifford Stein.
2. https://www.topcoder.com/community/data-science/data-science-tutorials/computational-complexity-section-1/
3. https://www.cs.cmu.edu/~adamchik/15-121/lectures/Algorithmic%20Complexity/complexity.html
4. https://www.hackerearth.com/practice/basic-programming/complexity-analysis/time-and-space-complexity/tutorial/
5. http://bigocheatsheet.com/ - contains complexities of standard sorting algorithms and standard data structures