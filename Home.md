# wheel-timer
## About
This project is an implementation of the famous wheel timer. I will not explain how it is working as it is already documented on google.<BR>
See [here](http://lwn.net/Articles/156329/) for more details.<BR>
## Benchmark
### Specificity
I create a little benchmark in order to have an idea about performance. It is very trivial but it helps to check the limit of this C++ implementation of wheel timer.<BR>
It starts the wheel timer with a specific tick duration and adds x jobs sequentially.
Then all jobs should timeout after 1 minute.
### System
core I7 920 24GB RAM (tribands), linux mint 18 4.4.0-38-generic x86_64 x86_64 x86_64 GNU/Linux <BR>
### First run
I create 1 000 000 jobs which should timeout after 1 minute.<BR>
The wheel timer ticks every 1 millisecond.<BR>
```
Results:
Time to add Jobs: 463 ms
max: 60 095 ms
min: 59 999 ms
```
As I would like to tick every 1 ms, I can say that for 1 000 000 jobs timeout with an error of 0.15% (59 999 and 60 001 are acceptable). This is due to the tick duration of 1 ms which consume a lot of CPU.
### Second run
I create 1 000 000 jobs which should timeout after 1 minute.<BR>
The wheel timer ticks every 5 milliseconds.<BR>
```
Results:
Time to add Jobs: 405 ms
max: 60 000 ms
min: 59 995 ms
```
As I would like to tick every 5 ms, I can say that for 1 000 000 jobs timeout with an error of 0% (59 995 and 60 005 are acceptable). 
### Third run
I create 100 000 jobs which should timeout after 1 minute.<BR>
The wheel timer ticks every 1 millisecond.<BR>
```
Results:
Time to add Jobs: 50 ms
max: 60 000 ms
min: 59 999 ms
```
As I would like to tick every 1 ms, I can say that for 100 000 jobs timeout with an error of 0% (59 999 and 60 001 are acceptable).<BR>

So we can conclude that there is a factor between the number of jobs and the tick duration of the wheel.<BR>
But in a real world the number of job which timeout is probably less than 10% and in an ideal world it should be 0%. So it could probably have a greater number of jobs without losing accuracy.