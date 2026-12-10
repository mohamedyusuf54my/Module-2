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
<img width="455" height="347" alt="Screenshot 2026-12-10 212119" src="https://github.com/user-attachments/assets/905615d1-2e09-40a5-8f20-172b884616b2" />


## Output
<img width="310" height="111" alt="Screenshot 2026-12-10 212126" src="https://github.com/user-attachments/assets/916a9df8-caf6-45b7-9ca9-df809f08063f" />


## Result
Thus, the Python program to check whether a given number is a palindrome using loops was written and executed successfully, and the output was verified.
