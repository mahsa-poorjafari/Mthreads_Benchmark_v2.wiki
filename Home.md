## Benchmark of Multithreading programming with C++.
This is a simple simulation of an Autonomous system. The purpose of this project was to understand multithreding programming. It is written in C++ with Pthread library.
Three scenarios have been defined, which simulate three requests of a driver. 

The below image is the use case diagram as the overview of the system.

### Use case Diagram
![Use Case Diagram](https://github.com/mahsa-poorjafari/Mthreads_Benchmark_v2/blob/master/UML_digrams/Use_case_D.png)

### First Scenario
As a first step, the driver wants to start the engine. Each thread will call one of the functions which are located in startengine.cpp file. The following tasks need to be done before the engine starts in order to give the driver some notification.
* The fuel tank capacity [FULL, HALF EMPTY, EMPTY] 
* The battery Status [HIGH, MEDIUM, LOW]
* Seat belt status [Open, CLose]
* Check if Wipers are needed. For this task, the window screens must be checked first. The check of the front and back Window screens will be done by two threads. 
* Check if any air conditioner is needed. For this task, the temporal check is needed. Based on the four status of the weather [Freezing, Cold, good, Hot], cooler or heater will turn on or nothing is happening.

