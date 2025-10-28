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
<img width="771" height="240" alt="Screenshot 2025-10-27 214922" src="https://github.com/user-attachments/assets/6f47912e-3afb-45c8-b9b6-6b64d6b236ee" />

Ghidra Analysis
<img width="1211" height="267" alt="Screenshot 2025-10-27 214930" src="https://github.com/user-attachments/assets/4dc0145c-b9f6-4159-b997-d39945969b78" />

Located the string in Ghidra and traced references to the parent function.

Decompiled C code revealed a hex value being compared to user input.

Flag Extraction
Converted the identified hex value to decimal, which yielded the flag.

<img width="788" height="398" alt="Screenshot 2025-10-27 215001" src="https://github.com/user-attachments/assets/cbfb15d6-86d4-43f6-b1c7-04ee2e798052" />

Task #3: Level-2.exe
Objective
Bypass a conditional check through binary patching.

Methodology
Strings Analysis
Identified the string "[Get Ready For L4 ;)]" indicating a patched state.
<img width="578" height="99" alt="Screenshot 2025-10-27 215323" src="https://github.com/user-attachments/assets/71b4fd6d-3fcf-4d46-9923-b0da4c51d40a" />

Ghidra Analysis

Decompilation showed a comparison between user input and a local variable.

Assembly inspection revealed a jump instruction leading to a failure message.

Binary Patching was intended to be used to modified the conditional jump instruction in Ghidra to bypass the check.
But ghidra kindly reveals the original flag as it gets assigned to a variable.
<img width="923" height="308" alt="Screenshot 2025-10-27 215850" src="https://github.com/user-attachments/assets/3c1173dd-64e2-4371-bc04-59c2ed90ad18" />


Task #4: Level-3.exe
Objective
Recover the master password from a modified variable.

Methodology
Strings Analysis
Located the string "Rooted !!!" indicating successful authentication.

Ghidra Analysis

Decompilation revealed a XOR operation within a loop, modifying the master password.

going to the referenced function, we can see hex of the flag being uploaded in memory.

<img width="1271" height="446" alt="Screenshot 2025-10-27 220409" src="https://github.com/user-attachments/assets/226a30eb-450c-4a79-b342-995d37c0a9dc" />


Task #5: Level-4.exe
Objective
Decrypt an encoded output to reveal the flag.
<img width="845" height="104" alt="Screenshot 2025-10-27 220650" src="https://github.com/user-attachments/assets/c17942c9-a3b4-4b91-a378-07e6f8c9a56b" />

Methodology
Initial Observation
The program output Amcm↨QBu^YP+lD↨V1pvY^BdR` suggested encrypted content.

Ghidra Analysis
<img width="952" height="722" alt="Screenshot 2025-10-27 221228" src="https://github.com/user-attachments/assets/cfac243b-31f2-4cf6-82ec-e00dc5620e61" />

Traced the printf function to identify the output routine.

Located the function responsible for generating the encoded string.

going to the reference of the encrypting function, revelas the original flag before encryption.
<img width="941" height="466" alt="Screenshot 2025-10-27 221705" src="https://github.com/user-attachments/assets/9a01b142-0546-4f6f-9832-40055c128eaa" />
