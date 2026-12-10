## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
<img width="656" height="286" alt="Screenshot 2026-12-10 204941" src="https://github.com/user-attachments/assets/9eca9ff0-8d90-4ae4-9303-33018d2811e4" />



## Output
<img width="405" height="216" alt="Screenshot 2026-12-10 204948" src="https://github.com/user-attachments/assets/7a75b1ad-2da8-4812-a5f4-38ba1ce0c5a6" />

## Result
Thus, the Python program to generate Pascal's Triangle for the given number of rows was written and executed successfully, and the output was verified.
