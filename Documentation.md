## Benchmark of Multithreading programming with C++.
This is a simple simulation of an Autonomous system. The purpose of this project was to understand multithreding programming. It is written in C++ with Pthread library.
Three scenarios have been defined, which simulate three requests of a driver. 

The below image is the use case diagram as the overview of the system.

### Use case Diagram
![Use Case Diagram](https://github.com/mahsa-poorjafari/Mthreads_Benchmark_v2/blob/master/UML_digrams/Use_case_D.png)

### First Scenario (Start The Engine)
As a first step, the driver wants to start the engine. Each thread will call one of the functions which are located in `startengine.cpp file`. The following tasks need to be done before the engine starts in order to give the driver some notification.
* The fuel tank capacity [_FULL, HALF EMPTY, EMPTY_] 
* The battery Status [_HIGH, MEDIUM, LOW_]
* Seat belt status [_Open, CLose_]
* Check if Wipers are needed. For this task, the window screens must be checked first. The check of the front and back Window screens will be done by two threads. 
* Check if any air conditioner is needed. For this task, the temporal check is needed. Based on the four status of the weather [_Freezing, Cold, good, Hot_], cooler or heater will turn on or nothing is happening.

_**Sequence Diagram of the First Scenario**_
![Sequnce Diagram Scenario1](https://github.com/mahsa-poorjafari/Mthreads_Benchmark_v2/blob/master/UML_digrams/Seq_D_RW_Scenario1.png)

### Second Scenario (Power the Windows)
For each window, there is a function which runs by an individual thread. If the driver wants to Open/Close all windows at once, 4 thread will start 4 functions.
* Driver side windows
* Passenger Front window
* Passenger BackRight window
* Passenger BackLeft window
![](https://github.com/mahsa-poorjafari/Mthreads_Benchmark_v2/blob/master/UML_digrams/Seq_D_Scenario2.jpg)
### Thirds Scenario (Park the Car)
The driver decides to park the car and let's say informs the system by clicking a button.
Then the system will check three things:
* _Speed_, Which will decrease the speed if it is needed.
* _Obstacles_ will be checked by cameras.
* _Doors_ to be locked.

![](https://github.com/mahsa-poorjafari/Mthreads_Benchmark_v2/blob/master/UML_digrams/Seq_D_Scenario3.jpg)