# What is a PLA?
A Programmable Logic Array(PLA) is a structured-logic element composed of a set of inputs and their complements followed by two stages of logic.
1. The first stage uses AND gates to generate product terms.
2. The second stage uses OR gates to generate sum terms.
![Pasted image 20240314124642](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/67193041/ec051a7c-b7e2-4067-9d11-3748049890fd)

# Why use PLAs?
**Sum of products** are one of the two ways to form a canonical expression. Given that every logic function can be implemented using a canonical expression, PLAs can provide an implementation to virtually any design.

# How to implement a PLA-based design:
*Consider the following 1-bit full adder:*<br>
<img src=https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/67193041/40f49c54-4cc9-414d-b56c-da6057975dde, width=20%, height=20%>

*The truth table for the same is as shown below:*

| Inputs |     |         | Outputs  |     |
| ------ | --- | ------- | -------- | --- |
| A      | B   | carryin | carryout | Sum |
| 0      | 0   | 0       | 0        | 0   |
| 0      | 0   | 1       | 0        | 1   |
| 0      | 1   | 0       | 0        | 1   |
| 0      | 1   | 1       | 1        | 0   |
| 1      | 0   | 0       | 0        | 1   |
| 1      | 0   | 1       | 1        | 0   |
| 1      | 1   | 0       | 1        | 0   |
| 1      | 1   | 1       | 1        | 1   |

We know that we can derive a canonical expression in the form of sum of products from the above truth table.
$sum = A\cdot B\cdot \overline{carryin}+\overline{A}\cdot B\cdot \overline{carryin}+\overline{A}\cdot\overline{B}\cdot carryin+A\cdot B\cdot carryin$ <br>
$carryout=B\cdot carryin+A\cdot carryin+A\cdot B$

This circuit can be easily implemented as shown below: <br>
![Full_Adder_PLA](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/67193041/effef3c5-26c7-4340-ba0a-a9dd8f86658e)

**A PLA drawn using dots to indicate**
**the components of the product terms and sum**
**terms in the array is shown below:**

<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/a2711bba-4e59-44b3-89ed-06ad3e60504e" width=75% height=75%>
