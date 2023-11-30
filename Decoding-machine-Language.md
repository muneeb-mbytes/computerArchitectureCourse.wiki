# Decoding machine Language
### 
**Encoding** involves assembler which translates assembly language to machine language,by encoding assembly instructions with their binary representation.
### 
**Decoding Machine Language** involves disassembler which translates binary machine language into assembly language-the inverse operation to that of an assembler.
### 
Sometimes it becomes a necessity to convert machine language to the original assembly language.
* Lets take an example of a machine instruction which is in hexadecimal format **hex(00578833)**
* The first step is converting hexadecimal to binary:
### 
    0000 0000 0101 0111 1000 1000 0011 0011
* To know how to interpret the bits, we need to determine the instruction format, and to do that we first need to determine the opcode. The opcode is the **rightmost 7 bits**, or **0110011**(this indicates that the instruction format that is used here is the **r-type**).
* Thus, we can parse the binary format into fields listed in figure given below.





|**funct7**|**rs2**|**rs1**|**funct7**|**rd**|**opcode**|
|:--------|:-----------------------------------------------|:-----------------------------------------------|:-----------------------------------------------|:-----------------------------------------------|:-----------------------------------------------|
|**0000000**|**00101**|**01111**|**000**|**10000**|**0110011**|



