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
Step 8 : 
