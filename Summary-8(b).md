# Programmable Logic Array (PLA)

A Programmable Logic Array (PLA) is a configurable digital logic device used to implement combinational logic circuits. It consists of two programmable planes: the AND plane and the OR plane. These planes allow the PLA to realize any Boolean function by configuring the connections within them.
PLA's are used to build reconfigurable digital circuits. It Combines memory and logic. It is similar to ROM but lacks full variable decoding and min-term generation. It Doesn't require programming like C and C++.

![image](https://github.com/user-attachments/assets/63a55ca9-52f5-443f-be69-6722271af3be)

# Why PLA's?

![image](https://github.com/user-attachments/assets/e855d9d0-ace2-4207-a33e-df3241ec59ab)

# How to Implement a PLA-Based Design?

![image](https://github.com/user-attachments/assets/f37d60a9-5881-472b-9834-95e9304a219b)

### Example-1:

Consider a 1 bit Full Adder

![image](https://github.com/user-attachments/assets/23eb9aa3-6c7c-4951-a593-5c09d0d07ae3)

Truth table for the given block
![image](https://github.com/user-attachments/assets/32540b65-b07f-4010-a5ed-73c67c82566f)

Find a minimal short form for the given function

![image](https://github.com/user-attachments/assets/75eef7c2-7474-4c81-be20-cf1066314fec)

Find the number of input buffer(Combination of variables in normal and complemented form)required.
No. of input buffer = 3 (no. of variables)

Find required number of AND and OR gate
No. of programmable AND gate =7 (no. of min terms (not repeated))
No. of programmable OR gate= 2 (no. of functions) [Here it is Sum and Carry]

![image](https://github.com/user-attachments/assets/a6e8893f-f574-4646-922a-5576fe546d4c)

### Example-2:

Consider an expression:

![image](https://github.com/user-attachments/assets/2b0a078e-311f-41c9-ad63-b146ea235545)

Simplified expression:

![image](https://github.com/user-attachments/assets/2812d7a5-07e6-4090-b13f-6a5d23b5d426)

Implementation of PLA:

![image](https://github.com/user-attachments/assets/34ab8b12-4ca4-417d-b265-8715c719a523)

Where,

![image](https://github.com/user-attachments/assets/45dd392d-2c80-43dc-8682-fecdac7b8e00)


The above is the input buffer for random input X.
In the example given input buffer for variables A, B and C are provided.
The simplified form of the above is

![image](https://github.com/user-attachments/assets/d8e83802-74df-488d-9129-68c02d2b6400)

