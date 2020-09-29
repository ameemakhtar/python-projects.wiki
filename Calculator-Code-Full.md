print("Calculator In Python")
first_number = int(input("Please Enter First Number: "))
second_number = int(input("Please Enter Second Number: "))
operator = input("Please select operator +,-,*,/:  ")
result = 0
if operator == "+":
    result = first_number + second_number
if operator == "-":
    result = first_number - second_number
if operator == "*":
    result = first_number * second_number
if operator == "/":
    result = first_number / second_number
print(f"Result is:  {result}")
