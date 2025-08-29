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



CODE

#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>
#include <stdlib.h>

int main() {
    // Step 1: Declare variables
    pid_t pid, parent_pid, child_id, grandchild_id;

    // Step 2: Get the child id value using fork()
    child_id = fork();

    // Step 3: Check if fork() failed for child
    if (child_id < 0) {
        printf("Error at fork() child\n");
        exit(1);
    }

    // Step 4: Parent process block
    if (child_id > 0) {
        // Step 5: Get and print parent process ID
        pid = getpid();
        printf("I am Parent. My process ID is: %d\n", pid);
    }

    // Child process block
    if (child_id == 0) {
        // Step 6: Get grandchild id using fork()
        grandchild_id = fork();

        // Step 7: Check if fork() failed for grandchild
        if (grandchild_id < 0) {
            printf("Error at fork() grandchild\n");
            exit(1);
        }

        // Step 8: If not the grandchild (i.e., still in child)
        if (grandchild_id != 0) {
            // Step 9: Assign the process ID to my_pid
            pid_t my_pid = getpid();

            // Step 10: Print "I am child" and its PID
            printf("I am Child. My process ID is: %d\n", my_pid);

            // Step 11 & 12: Get and print parent PID
            parent_pid = getppid();
            printf("My parent's process ID is: %d\n", parent_pid);
        }

        // Step 13: Grandchild process
        else {
            printf("I am the Grandchild.\n");

            // Step 14: Print grandchild's process ID
            pid_t my_pid = getpid();
            printf("My process ID is: %d\n", my_pid);

            // Step 15: Print grandchild's parent process ID
            parent_pid = getppid();
            printf("My parent's process ID is: %d\n", parent_pid);
        }
    }

    return 0;
}
