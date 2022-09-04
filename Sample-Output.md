# Program for Reading/Writing User Input

The following program below is made for reading and writing user input continuously: 
```
        ;this is the beginning of the program and also a comment.
        org    100 ; This specifies where the program starts, by default it should be 100. 
hi      read    x ; This takes user input and puts it both into the memory storage x and the address under the label 'hi.' 
        load    1,x ; This loads the value from x and puts it into register 1. 
hay     store   1,y ; This stores the value from 1 into y. 
        write    1,x ; The contents of x are outputed. Register 1 is ignored. 
        bp      1,hi ; If the contents of register 1 are greater than 0, go to address 'hi'.  
        halt ; This stops the execution of the machine language code. If we go past this, it's an error.

; However, we still can use assembly language instructions, particularly for defining storages and constants.
x      dc      5 ; defines a constant of 5 under label x 
y      ds      99 ; defines a storage of capacity 99 under y. 
b      dc      555 ; defines a constant of 555 under b. 
a      dc      100 ; defines a constant of 100 under a. 
       end ;indicates there are no more statements to translate. 
```

Produces the following output: 

![The output the test input program.](https://github.com/pw45000/VC-8000/blob/Experimental/VC-8000%20Fictional%20Computer/test_input.png?raw=true)

# Factorial Program

This is a program that takes in the user's input and outputs the factorial of the user's input:

```
        org 100
        read 0, n ;reads in input into address n. Register 0 is ignored. 
more    load  1, n ;loads the value of 1 into n. This statement is saved under the label 'more' so we can go back to it later.

;Here is a comment that sit on its own line. Also below is where machine language is stored.
        mult 1, fac ; multiplies the value of register 1 into the contents of address fac. Note that we don't need to define constants before using them.
        store 1, fac ; stores the value of register 1 into the address fact. 
        load 1, n ; Inputs the contents of address n into register 1. 
        sub 1, one ; Subtract the contents of register 1 from the contents of address one.
        store 1, n ; stores the value of register 1 into address n. 
        bp 1,more ; Go to address more if register 1 is positive.
        write 0, fac ; Contents of address fac are displayed. 
        halt ; stops execution of machine language.

        
        ;This is where we can only use assembly commands. Particularly, useful for defining labels and constants.
n       ds 100 ; A placeholder to demonstrate that the VC8000 can define a storage of space 100.
fac     dc 1 ; defines a constant of 1 under label fac. 
one     dc 1 ; defines a constant of one under label one. 
test    dc 1234 ; Demonstration of the fact that the VC8000 can store large constants. 
        end ;indicates there are no more statements to translate. 
```


![A picture of the factorial program's output.](https://github.com/pw45000/VC-8000/blob/Experimental/VC-8000%20Fictional%20Computer/factorial.png)