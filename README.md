# OS-Lab
write a C program to display PID and PPID using system call
---
Step 1 : Declare the variables pid.parent pid, child id and grandchild id
Step 2 : Get the child id value using system 
Step 3 : if child id value is less than or equal to 0 then print as "error at fork() child". ---------------
Step 4 : if child id != 0 then using getpid() system call get the process id (else print the process id)----------
Step 5 : Print "I am Parent" and print process id
Step 6 : Get the grandchild id value using system call fork()
Step 7 : if the grandchild id value is less than zero then print as"error at fork() grandchild".
Step 8 : if the grandchild id !=0 then using getpid system call get the process id 
Step 9 : Assign the value of pid to my pid 
Step 10 : Print "I am child" and print the value of my pid.
Step 11 : Get my parent pid value using systems call getpid().
Step 12 : Print "My parent's process id" and its value 
Step 13 : Else print "i am the grand child"
Step 14 : Get the grandchild's process id using getpid() and print it is as "my process id".
Step 15 : Get the grandchild's parent process id using getpaid() and print it as "my parents process id"
