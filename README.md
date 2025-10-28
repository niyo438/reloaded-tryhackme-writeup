# reloaded-tryhackme-writeup
Executive Summary
This document outlines the methodology for analyzing five progressively complex Windows executables to extract hidden flags. The analysis employs static techniques using tools such as strings and Ghidra in windows 10 flare virtual machine.

Task #1: Level-0.exe
Objective
Locate the flag using static analysis.

Methodology
Strings Analysis
Executed the strings command identify potential flags:


strings Level-0.exe 
Result
The flag was directly visible in the strings output.


Task #2: Level-1.exe
Objective
Extract the flag despite its absence in plain strings.

Methodology
Initial Strings Analysis
The string "Thats ur lucky number !!!" was identified as a key output message.

Ghidra Analysis

Located the string in Ghidra and traced references to the parent function.

Decompiled C code revealed a hex value being compared to user input.

Flag Extraction
Converted the identified hex value to decimal, which yielded the flag.

Task #3: Level-2.exe
Objective
Bypass a conditional check through binary patching.

Methodology
Strings Analysis
Identified the string "[Get Ready For L4 ;)]" indicating a patched state.

Ghidra Analysis

Decompilation showed a comparison between user input and a local variable.

Assembly inspection revealed a jump instruction leading to a failure message.

Binary Patching was intended to be used to modified the conditional jump instruction in Ghidra to bypass the check.
But ghidra kindly reveals the original flag as it gets assigned to a variable.


Task #4: Level-3.exe
Objective
Recover the master password from a modified variable.

Methodology
Strings Analysis
Located the string "Rooted !!!" indicating successful authentication.

Ghidra Analysis

Decompilation revealed a XOR operation within a loop, modifying the master password.

going to the referenced function, we can see hex of the flag being uploaded in memory.



Task #5: Level-4.exe
Objective
Decrypt an encoded output to reveal the flag.

Methodology
Initial Observation
The program output Amcm↨QBu^YP+lD↨V1pvY^BdR` suggested encrypted content.

Ghidra Analysis

Traced the printf function to identify the output routine.

Located the function responsible for generating the encoded string.

going to the reference of the encrypting function, revelas the original flag before encryption.
