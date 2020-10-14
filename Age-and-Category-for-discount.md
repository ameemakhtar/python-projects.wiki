age = int(input("Please Enter Your Age: "))
category = ['Child', 'Teenager', 'Adults', 'Senior Citizen']

if age <= 10:
    print(category[0])
    print("You Can Travel For Free")
elif age <= 17:
    print(category[1])
    print("You Can Avail 70% Discount")
elif age <= 30:
    print(category[2])
    print("You Can Avail 30% Discount")
elif age <= 40:
    print(category[2])
    print("You Can Avail 40% Discount")
elif age <= 50:
    print(category[2])
    print("You Can Avail 50% Discount")
else:
    print(category[3])
    print("You Can Avail 80% Discount")