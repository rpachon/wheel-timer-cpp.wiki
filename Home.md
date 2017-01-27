# wheel-timer
## About
This project is an implementation of the famous wheel timer. I will not explain how it is working as it is already documented on google.<BR>
See [here](http://lwn.net/Articles/156329/) for more details.<BR>
## Benchmark
### Specificity
I create a little benchmark in order to have an idea about performance. It is very trivial but it helps to check the limit of this C++ implementation of wheel timer.<BR>
I create 1 000 000 jobs which should timeout after 1 minute.<BR>
The wheel timer ticks every 1 millisecond.
### System
core I7 920 24GB RAM (tribands), linux mint 18 4.4.0-38-generic x86_64 x86_64 x86_64 GNU/Linux <BR>
java version "1.8.0_102"<BR>
Java(TM) SE Runtime Environment (build 1.8.0_102-b14)<BR>
Java HotSpot(TM) 64-Bit Server VM (build 25.102-b14, mixed mode)<BR>
### First run
I create 1 000 000 jobs which should timeout after 1 minute.<BR>
The wheel timer ticks every 1 millisecond.<BR>
Results:<BR>
Time to add Jobs: 463 ms<BR>
max: 60 095 ms<BR>
min: 59 999 ms<BR>
### Second run
I create 1 000 000 jobs which should timeout after 1 minute.<BR>
The wheel timer ticks every 5 milliseconds.<BR>
Results:<BR>
Time to add Jobs: 405 ms<BR>
max: 60 000 ms<BR>
min: 59 995 ms<BR>
### Third run
I create 100 000 jobs which should timeout after 1 minute.<BR>
The wheel timer ticks every 1 millisecond.<BR>
Results:<BR>
Time to add Jobs: 50 ms<BR>
max: 60 000 ms<BR>
min: 59 999 ms<BR>