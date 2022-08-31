# The VC8000 Assembly Language

  
The following is a summary of the assembly language for the VC8000. 
## Statement Format:

An assembly language statement consists of from one to four fields. These are:

-   Label - used to reference the statement. It is optional.
-   Operation Code - a symbolic name for the number machine language op code.
-   Operand1 - this is a register number for a machine language equivalent or a constant for an instruction to the assembler. (See later in this document)
-   Operand2 - Used as a label (address) or a register. For a Assembler instructions this will not be used.

Labels start in column 1, all other fields separated by blanks and/or tabs. A label will be used in place of a numeric address to specify the location of an instruction or memory.

## Symbolic Operation Codes:

This are name for the various machine language operation code.

01 ADD 02 SUB 03 MULT 04 DIV 05 LOAD  
06 STORE 07 ADDR 08 SUBR 09 MULTR 10 DIVR  
11 READ 12 WRITE 13 B 14 BM 15 BZ  
16 BP 17 HALT

Symbols: (I.e. labels and operands) are from 1 to 10 characters in length, the first of which is a letter and the remaining may be letters and digits.

## Addresses:

An address my be specified by a label. Labels should be at the beginning of their respective line, regardless of indentation due to how the data is parsed.

## Assembler Language Instructions:

DC - define constant. The constant is a decimal integer placed in the operand field.  
DS - define storage. The operand specifies the number of words of storage to be set aside.  
ORG -define origin. The operand specifies the address at which the translation of the next instruction will be generated,  
END – indicates that there are no additional statements to translate.

## Comments:

Data after a ";" is a comment. Comments may appear anywhere within an instruction or by themselves. Blank lines are ignored.

## Case Sensitivity

All symbols will be case sensitive. Operation codes may be written in upper or lower case or some combination of the two. So they are case insensitive.

## Example:

The following is an assembler language program which will read in a number "n" and then compute and print the value of n!.  

> org 100  
> read 0, n  
> more load 1, n; This is a comment  
>   
> ;Here is a comment that sit on its own line.  
> mult 1, fac  
> store 1, fac  
> load 1, n  
> sub 1, one  
> store 1, n  
> bp 1,more  
> write 0, fac  
> halt  
> n ds 100; just to show that you code can handle big areas.  
> fac dc 1  
> one dc 1  
> test dc 1234 ; show your program can handle big constants.  
> end