# [Sistemi Operativi]CPU Scheduler Simulator

## Installation guide 

In order to install this code you have to clone it first:

### In linux terminal

```
git clone https://github.com/FrancescoSpena/SO_project.git
cd SO_project
```
Inside you create a build folder and follow this command: 
```
mkdir build && cd build 
cmake ..
make 
```

You can now use thi program with:
```
cd example/
../bin/main <num_core> <file.txt>
```

example of use: 
```
../bin/main 2 p*.txt
```
