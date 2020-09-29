percentage = int(input("Enter Your Percentage: "))
grade = ""
if percentage >= 90:
    grade = "You have passed exam with A"
elif percentage >= 80:
    grade = "You have passed exam with B"
elif percentage >= 70:
    grade = "You have passes exam with C"
elif percentage >= 60:
    grade = "You have passes exam with D"
else:
    grade = "Sorry, Better luck bext time"
print(grade)