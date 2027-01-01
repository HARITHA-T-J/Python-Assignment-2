# Python-Assignment-2
Data Structures - List, Dictionary, Set &amp; Conditional Statements
List (Creation, Modification and Access):
1. List Creation:
a. Create a list named age_list with five integer elements. For eg., [24, 25, 26, 27, 28]
age_list = [24, 25, 26, 27, 28]
print(age_list)
b. Create a list named name_list with five string elements.
name_list = ["Anu", "Ammu", "Resh", "Arun", "Anju"]
print(name_list)
2. List Operations / Modifications:
a. Append the string "Yazhini" to name_list
name_list.append("Yazhini")
print(name_list)
b. Insert the element 30 at index 2 in age_list.
age_list = [24, 25, 26, 27, 28]
age_list.insert(2, 30)
print(age_list)
c. Remove the string "Yazhini" from name_list.
name_list.remove("Yazhini")
print(name_list)
d. Pop the last element from age_list.
age_list = [24, 25, 30, 26, 27, 28]
age_list.pop()
print(age_list)
e. Extend the age_list with additional ages [29, 30, 26].
age_list = [24, 25, 30, 26, 27]
age_list.extend([29, 30, 26])
print(age_list)
f. Sort age_list in descending order.
age_list = [24, 25, 30, 26, 27, 29, 30, 26]
age_list.sort(reverse=True)
print(age_list)
g. Find Max age, Min age and sum of all ages from age_list.
max_age = max(age_list)
min_age = min(age_list)
total_age = sum(age_list)
print("Maximum Age:", max_age)
print("Minimum Age:", min_age)
print("Sum of all Ages:", total_age)
3. Accessing List Elements:
a. Print the first element of name_list.
print(name_list[0])
b. Print the last element of name_list
print(name_list[-1])
c. Print the elements from index 2 to index 4 in name_list.
print(name_list[2:5])
d. Print the elements of name_list in reverse order.
print(name_list[::-1])
Dictionary (Creation, Modification and Access):
a. Create a dictionary named student_marks that maps the names of five
students to their marks (use scale of from 0 to 100)
student_marks = {"Anu": 85, "Ammu": 92,"Resh": 78, "Arun": 88, "Anju": 95}
print(student_marks)
b. Access and print the mark of a specific student, of your choice.
print(student_marks["Resh"])
c. Add a new student "Janani" with a mark of 80 to the student_marks dictionary
student_marks["Janani"] = 80
print(student_marks)
d. Update the mark of any one older student to 82.
student_marks["Resh"] = 82
print(student_marks)
e. Use the keys(), values(), and items() methods to print all keys, values, and
key-value pairs in the student_marks dictionary.
print("Student Names:", student_marks.keys())
print("Student Marks:", student_marks.values())
print("Student Names and Marks:", student_marks.items())
Sets (Operations):
a. Create a set called my_set with following values:
['a','e','i','o','u','a','a','i']
my_set = {'a', 'e', 'i', 'o', 'u', 'a', 'a', 'i'}
print(my_set)
b. Attempt to change the value of my_set[4] = 's'. If code throws an error, provide
an explanation.
there is no 's' in the list so insert 's' to the list .
c. Create two sets:
set1 with values: {1, 3, 5, 7, 9}
set2 with values: {2, 3, 5, 8, 10}
set1 = {1, 3, 5, 7, 9}
set2 = {2, 3, 5, 8, 10}
print("Set 1:", set1)
print("Set 2:", set2)
d. Compute and print the union and intersection of set1 and set2.
print("Union:", set1.union(set2))
print("Intersection:", set1.intersection(set2))
Operators & Conditional Statements :
(IF, ELIF, ELSE)
Performance Category Program:
1. Prompt user for Input. Score range should be from 0 to 10 (both inclusive).
   score = int(input("Enter your score (0 to 10): "))
   print("Your Score:", score)
2. Find the performance category based on the input score using following criteria:
a. Above Average: Score greater than 7
b. Average: Score between 4 and 7(both inclusive)
c. Below Average: Score lesser than 4
if score > 7:
    print("Above Average")
elif score >= 4 and score <= 7:
    print("Average")
else:
    print("Below Average")
   
4. Additional Step: You can give a prompt of your choice to each category.For eg: If score below average “Need to Improve your performance, consistent
practice will lead to better results”.

    if score < 0 or score > 10:
    print("Invalid Score. Please enter a score between 0 and 10.")
elif score > 7:
    print("Above Average: Excellent performance! Keep up the good work.")
elif score >= 4:
    print("Average: Good effort! Keep practicing, there's room for improvement.")
else:
    print("Below Average: Need to improve your performance. Consistent practice will lead to better results.")
