# Compare-Digits

Question Explanation:

The program is designed to check two conditions for a given two-digit number N:

Whether N is greater than 25.
Whether the first digit of N is greater than the second digit.

Logical Approach:

Read Input:

Read the two-digit number N as a string.

Check if N is Greater Than 25:
Convert N to an integer and compare it with 25. Store the result (True/False) in part.

Compare the First and Second Digit:
Extract the first and second digits from the string N.
Convert these digits to integers and compare them. Store the result (True/False) in result.

Output:
Print the boolean value of part in the first line.
Print the boolean value of result in the second line.

Example for Clarity:

If the input N is 28:
The integer value of 28 is greater than 25, so the first output is True.
The first digit (2) is not greater than the second digit (8), so the second output is False.
The output will be:

True
False
