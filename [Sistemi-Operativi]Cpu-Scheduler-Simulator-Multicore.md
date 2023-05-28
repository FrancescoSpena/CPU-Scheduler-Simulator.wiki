Welcome to the wiki! <br/>
Below you will find a brief description of the task, code structure, and a handy installation guide.


## Task
The objective of this task was to implement a CPU scheduler simulator with a configurable number of cores. <br/>
The scheduler utilizes a Shortest Job First (SJF) preemptive policy to select the next process to execute. <br/>
At each simulation step, there is a system capable of predicting the next value of the time quantum by using a low-pass filter that attenuates spikes through exponential averaging, according to the following formula:

$$ 
\hat{b}_{t+1}= \alpha b_t + (1 - \alpha)\hat{b}_t 
$$

In the following code, processes are represented as files containing the following information: 
* process pid 
* arrival time 
* CPU burst 
* I/O burst 


## Code structure
Below is an illustrative figure depicting the overall structure of the code: 

<center>

<img src="https://drive.google.com/uc?export=view&id=1QYtuoHJ85Bobi9VHxfqnw4-UpLouue8A" width="700">

</center>

The code is based on dynamic modification of data structures at each simulation step. The figure below shows the most important ones:
* Fake OS: a structure capable of representing the mock operating system. It has knowledge of all the necessary information for the proper functioning of the simulation and process manipulation.
* Scheduler: the central structure that implements a preemptive SJF algorithm. It not only selects the next process to execute but also modifies the data structures related to the processes. It can determine the number of occupied processors and, if needed, reassign processes according to the optimal criterion defined by SJF.
* Fake Process: responsible for representing and managing the loading of all processes in a more convenient format for the rest of the program, using the input files provided.

The presented code was obtained by modifying existing structures. Specifically: 
* Fake OS: In the FakeOS structure, a list was added to keep track of processes in the running state, and an integer was introduced to represent the total number of system cores.
* Scheduler: The following header was subsequently added for the sake of organization.

## Installation guide 

In order to install this code you have to clone it first:

#### In linux terminal:

```
git clone https://github.com/FrancescoSpena/SO_project.git
cd SO_project
```
Inside, create a build folder and follow this command: 

```
mkdir build && cd build 
cmake ..
make 
```

You can now use this program with:
```
cd ../example/
../build/main <num_core> <name_files.txt>
```

example of use from the folder build: 
```
cd ../example/
../build/main 2 p*.txt
```
in this way the simulation was started by setting a number of cores equal to 2 and selecting all the files available in the example folder
