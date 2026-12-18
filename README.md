DSA ASSIGNMENT 3 - UNIVERSITY LABORATORY PRINTER QUEUE
Student Name: Syeda Ume Romaan
Roll Number: F24-0652
Assignment: ASSIGNMENT 3 - Real-World Data Structures (Service Management System)
Course: Data Structures and Algorithms, Department of Information Technology, University of Haripur
Language: C++
PROJECT DESCRIPTION
A menu-driven C++ simulation of a University Laboratory Printer Queue (assigned because the units digit of the roll number is U = 2).
Each record is a print request with a Record ID, student name, document, number of pages, lab and priority level.
All data structures are implemented manually using pointers and arrays. No STL containers (queue, deque, priority_queue, list, map, set, etc.) are used for the required operations.
Every time the program starts it prints the identification banner (full name, roll number, ASSIGNMENT 3) together with the date and time read automatically from the system clock using ctime.
PERSONALIZED PARAMETERS (ROLL NO. F24-0652)
RR, T, U: 52, 5, 2
Number of records N = 8 + (RR mod 5): 10
Record IDs: 5201 - 5210
Priority(k) = ((k x (U+2) + T) mod 3) + 1: 1, 2, 3, 1, 2, 3, 1, 2, 3, 1
VIP record ID (priority 1): 5299
Existing SearchID: 5203
MissingID: 5200
IMPLEMENTED DATA STRUCTURES AND OPERATIONS
Part 1: Queue using singly linked list (FIFO) - enqueue, dequeue, front, rear, isEmpty, display, empty-queue (underflow) handling
Part 2: Priority queue using sorted singly linked list - stable sorted insertion, remove/serve first, display after every insertion, serving order
Part 3: Deque using doubly linked list - insertFront, insertRear, deleteFront, deleteRear, display
Part 4A: Linear search on unsorted array - search for 5203 and 5200 with comparison count
Part 4B: Binary search on sorted array - own insertion sort, own binary search, low/mid/high shown at every iteration, comparison count
Equal priorities: a new node is inserted after every existing node whose priority number is less than or equal to its own, so records with equal priority are served in arrival order.
MENU
1. Part 1 - Queue (linked list)
2. Part 2 - Priority queue (sorted linked list)
3. Part 3 - Deque (doubly linked list)
4. Part 4A - Linear search
5. Part 4B - Binary search
6. Search any ID (linear + binary)
7. Run everything
0. Exit
COMPILATION AND RUNNING
Requires a C++ compiler such as g++ (C++11 or later).
Compile: g++ -std=c++11 -o Assignment3 Source_Code/Assignment3.cpp
Run on Linux or macOS: ./Assignment3
Run on Windows: Assignment3.exe
