first_number = input("Enter First Number: ")
second_number = input("Enter Second Number: ")

if first_number:
    if second_number:
        first_number = int(first_number)
        second_number = int(second_number)
        result = first_number + second_number
        print(result)
    else:
        print("Number required")
else:
    print("Username and password required")