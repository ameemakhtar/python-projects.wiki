#Lists in python
courses = ["C#", "PHP", "Python"]
courses.insert(1,"JAVA")
authors = ["Ameem","Aziz","Umer"]
authors.extend(courses)
print(authors)
# authors.extend = to add two lists with each other
# authors.remove = to remove specific item from the list
# authors.clear = to delete all the list
# authors.index = to check for the value available in the list
# authors.count = to count the specific value available in the list
print(courses.count("Python"))
print(courses.index("Python"))
courses.sort()
print(courses)
