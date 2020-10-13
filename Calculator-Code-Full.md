print("Calculator In Python")
first_number = int(input("Please Enter First Number: "))
second_number = int(input("Please Enter Second Number: "))
operator = input("Please select operator +,-,*,/: ")
result = 0
if operator == "+":
    result = first_number + second_number
    print(result)
elif operator == "-":
    result = first_number - second_number
    print(result)
elif operator == "*":
    result = first_number * second_number
    print(result)
else:
    operator == "/"
    result = first_number / second_number
    print(result)