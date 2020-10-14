age = int(input("Please Enter Your Age: "))

if age <= 10:
    print("Category: Child \n You can travel free")
elif age <= 17:
    print("Categogy: Teenager \n You can avail 70% Discount")
elif age <= 30:
    print("Category: Adult \n You can avail 30% Discount")
elif age <= 40:
    print("Category: Adult \n You can avail 40% Discount")
elif age <= 50:
    print("Category: Adult \n You can avail 50% Discount")
else:
    print("Category: Senior Citizen \n You can avail 80% Discount")