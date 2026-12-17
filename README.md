Built-in Functions -Binary Conversion Using Built-in Functions in Python
## Aim:
To write a Python program to convert the number 16 into its binary representation using built-in Python functions.

## 🧠Algorithm:
Assign the value 16 to a variable a.
Use the built-in bin() function to convert the number to binary.
Print the result.
## 🧾Program:
~~~
a = 16
binary_representation = bin(a)
print(binary_representation)
~~~
## Output:
<img width="1262" height="602" alt="image" src="https://github.com/user-attachments/assets/b6d924a6-b9b9-42f4-a470-8dc40f57a8a9" />

## Result:
Thus to write a Python program to convert the number 16 into its binary representation using built-in Python functions has been executed sucessfully.

## Functions in Python: Modulo Calculator
## 🎯Aim:
To write a Python program that defines a function which accepts two values and returns their modulo using the % operator.

## 🧠Algorithm:
Define a function called result that takes two arguments a and b.
Inside the function, compute the modulo using a % b.
Print the result of the modulo operation.
Get two integer inputs from the user.
Call the result function with the user-provided values.
## 🧾Program:
~~~
def result(a, b):
    print(a % b)

a = int(input("Enter the first number: "))
b = int(input("Enter the second number: "))
result(a, b)
~~~
## Output:
<img width="1152" height="542" alt="image" src="https://github.com/user-attachments/assets/de39dd3d-e595-4f84-bafd-0309e9728bb1" />

## Result:
Thus To write a Python program that defines a function which accepts two values and returns their modulo using the % operator has been executed sucessfully.

## Lambda Function in Python: Addition of Two Numbers
## 🎯 Aim:
To write a Python program that defines a lambda function which takes two arguments a and b, and returns their sum.

## 🧠 Algorithm:
Get two integer inputs from the user.
Use a lambda function to define a function f that returns a + b.
Call the function with the user inputs and print the result.
## 🧾 Program:
~~~
a = int(input("Enter the first number: "))
b = int(input("Enter the second number: "))
f = lambda a, b: a + b
result = f(a, b)
print("Sum:", result)
~~~
## Output:
<img width="1300" height="621" alt="image" src="https://github.com/user-attachments/assets/7a7b5a91-4396-456a-8915-60245e37d876" />

## Result:
Thus To write a Python program that defines a lambda function which takes two arguments a and b, and returns their sum has been executed sucessfully.

## 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python
This project demonstrates a simple Python program to generate Pascal’s Triangle, where the number of rows is provided by the user.

## 🎯 Aim:
To write a Python program that generates Pascal's Triangle using numbers. The number of rows is accepted from the user.

## 🧠 Algorithm:
Start the program.
Input the number of rows from the user.
Loop from 0 to the number of rows.
For each row:
Print appropriate spaces to shape the triangle.
Compute values using the formula:
[ C(n, k) = \frac{n!}{k!(n-k)!} ]
Print all rows of Pascal’s Triangle.
End the program.
## 🧪 Program:
~~~
import math
rows = int(input("Enter the number of rows: "))
for n in range(rows):
    # Print leading spaces to shape the triangle
    print(' ' * (rows - n), end='')
    for k in range(n + 1):
        # Compute the binomial coefficient using factorials
        val = math.factorial(n) // (math.factorial(k) * math.factorial(n - k))
        print(val, end=' ')
    print()
~~~
## Output:
<img width="1337" height="631" alt="image" src="https://github.com/user-attachments/assets/5854c8e5-927c-4154-b191-54b2cc308a11" />
## Result:
Thus To write a Python program that generates Pascal's Triangle using numbers. The number of rows is accepted from the user has been executed sucessfully.

## Loops in Python: Palindrome Number Checker
## 🎯Aim:
To write a Python program that checks whether a given number is a palindrome using loops.

## 🧠Algorithm:
Get input from the user and assign it to a variable num.
Assign the value of num to a temporary variable temp.
Initialize a variable rev to 0 (used to store the reversed number).
Use a while loop to reverse the digits:
While temp > 0:
rev = (10 * rev) + temp % 10
temp = temp // 10
After the loop, compare rev with num:
If equal, print that the number is a palindrome.
Else, print that it is not a palindrome.
## 🧾Program:
~~~
num = int(input("Enter a number: "))
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + (temp % 10)
    temp = temp // 10

if rev == num:
    print(f"{num} is a palindrome.")
else:
    print(f"{num} is not a palindrome.")
~~~
## Output:
<img width="1336" height="591" alt="image" src="https://github.com/user-attachments/assets/e7cf772c-8026-4388-afad-b80c59a992c5" />

## Result:
Thus To write a Python program that checks whether a given number is a palindrome using loops has been executed sucessfully.
