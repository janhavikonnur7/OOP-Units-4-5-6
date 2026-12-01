# Object Oriented Programming with C++ — Units IV, V & VI

This repository contains the C++ live-example programs from **Units IV, V and VI** of the course material *Unit-Wise Real-Time Applications and Live Examples (2026)*. Units I–III are intentionally excluded because they are maintained in a separate repository.

## Repository structure

```text
OOP-Units-4-6-GitHub/
├── Unit-4-Files-and-Streams/
│   ├── student-records-file-handling.cpp
│   ├── server-log-analyzer.cpp
│   └── binary-file-records.cpp
├── Unit-5-Exception-Handling-and-Templates/
│   ├── secure-banking-transaction.cpp
│   ├── generic-sorting-service.cpp
│   └── template-based-stack.cpp
└── Unit-6-STL/
    ├── employee-directory-salary-lookup.cpp
    ├── web-server-log-analysis.cpp
    └── student-grade-analytics.cpp
```

## Unit IV — Files and Streams
| Program | Concepts demonstrated |
|---|---|
| Student Records Using File Handling | `ifstream`, `ofstream`, CSV-style records, `getline()` and parsing |
| Server Log Analyzer | File reading, line parsing, `vector`, string search |
| Binary File for Fixed-Size Records | Binary mode, `read()`, `write()`, fixed-size records |

## Unit V — Exception Handling and Templates
| Program | Concepts demonstrated |
|---|---|
| Secure Banking Transaction Module | Custom exceptions, `try`, `throw`, `catch`, validation |
| Generic Sorting Service | Function templates and generic sorting |
| Template-Based Stack | Class templates and stack operations |

## Unit VI — Standard Template Library (STL)
| Program | Concepts demonstrated |
|---|---|
| Employee Directory and Salary Lookup | `vector`, `map`, `sort()`, `max_element()`, lambdas |
| Web Server Log Analysis | `vector`, `map`, `pair`, sorting and lambdas |
| Student Grade Analytics | `vector`, `set`, `map`, `priority_queue`, STL algorithms |

## Compile and run

A C++17 compiler such as GCC is recommended. Open a terminal in the folder containing a program and run:

```bash
g++ -std=c++17 -Wall -Wextra -Wpedantic program.cpp -o program
./program
```

Replace `program.cpp` with the filename you want to run. On Windows, run `program.exe` after compilation.

Some file-handling examples create their sample data files (such as `students.csv`, `server.log`, or `images.bin`) in the current working directory.

## Source and scope

Programs are organized from the supplied 2026 course document. This repository includes the nine **Live Example** programs in Units IV–VI. Unit mini-project descriptions and the integrated capstone are not included as executable code because the PDF presents them as project specifications rather than complete programs.
