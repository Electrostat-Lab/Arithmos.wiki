# Types of algorithm analysis tools :
## Experimental tools (low level analysis) : 
Involves implementing the method or the algorithm and calculating the `elapsedTime` which is the time the algorithm has spent since its start.
#### Approach : 
[Java]
```java
final long startTime = System.currentTimeMillis();
/* algorithm code here */
final long endTime = System.currentTimeMillis();
final long elapsedTime = endTime - startTime;
/* algorithm return */
```
Using CPU clocks : 
[C/C++]
```c
#include<iostream>
#include<ctime>
/* Directives */
const double* getCPUClock();
void algorithm();
/* Definitions */
const double* getCPUClock() {
   /* create a pointer mem location */
   clock_t* cpu = new clock_t();
   /* allocate the memory with the current cpu clock */
   *cpu = clock();
   /* get the time from the clock */
   const double* cpuTime = (double*) cpu;
   return cpuTime;
}

void algorithm() {
  const double startTime = *getCPUClock();
  /* algorithm code */
  const double endTime = *getCPUClock();
  /* algorithm return */
  const double elapsedTime = endTime - startTime;
  std::cout << "elapsedTime in seconds = " << elapsedTime / CLOCKS_PER_SEC;
}


int main() {
    algorithm();
    return 0;
}

```
[Python]
```py
# importing time module
import time

def algorithm() :  
/* algorithm start */
startTime = time.clock()
/* algorithm code goes here */
endTime = time.clock()
/* algorithm returns */
elapsedTime = endTime - startTime
```

### Pros :+1: 
- Easy to manipulate in code, despite of previously unknown complexity type (function type) for unknown source code for example.
- Keeps track of the current system state while running the algorithm (as it calculates the actual time, the method spends).
- Shows the difference when running the same algorithm on different operating systems and/or on different environments. 

### Cons :-1: 
- Not so accurate in some cases especially when CPU units are full.
- Different code may be needed when changing the environment.
---
## Mathematical tools (higher level analysis) : 