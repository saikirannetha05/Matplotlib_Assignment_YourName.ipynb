# Matplotlib_Assignment_YourName.ipynb
import matplotlib.pyplot as plt
import numpy as np

study_hours = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
marks_obtained = [45, 50, 55, 60, 68, 75, 82, 88, 92, 95]

students = ['Alice', 'Bob', 'Charlie', 'David', 'Eve']
math_scores = [85, 78, 92, 88, 76]
science_scores = [78, 85, 88, 82, 90]

marks_distribution = [45, 52, 58, 63, 67, 71, 55, 60, 65, 70, 
 75, 80, 85, 90, 48, 54, 59, 64, 69, 74,
79, 84, 89, 50, 56, 62, 68, 72, 78, 83,
88, 46, 53, 61, 66, 73, 77, 82, 87, 92,
49, 57, 64, 70, 76, 81, 86, 91, 95, 51]

activities = ['Sports', 'Music', 'Arts', 'Drama', 'Debate']
student_count = [45, 30, 25, 15, 35]

# Line Plot
plt.figure()
plt.plot(study_hours, marks_obtained, marker='o')
plt.xlabel("Study Hours")
plt.ylabel("Marks Obtained")
plt.title("Student Performance Analysis")
plt.show()

# Scatter Plot
plt.figure()
plt.scatter(study_hours, marks_obtained)
plt.xlabel("Study Hours")
plt.ylabel("Marks Obtained")
plt.title("Student Performance Analysis")
plt.show()

# Grouped Bar Chart
x = np.arange(len(students))
width = 0.35

plt.figure()
plt.bar(x - width/2, math_scores, width, label='Math')
plt.bar(x + width/2, science_scores, width, label='Science')

plt.xlabel("Students")
plt.ylabel("Scores")
plt.title("Student Performance: Math vs Science")
plt.xticks(x, students)
plt.legend()
plt.show()

# Histogram
plt.figure()
plt.hist(marks_distribution, bins=10)
plt.xlabel("Marks Range")
plt.ylabel("Number of Students")
plt.title("Distribution of Student Marks")
plt.show()

# Pie Chart
explode = [0.1, 0, 0, 0, 0]

plt.figure()
plt.pie(student_count, labels=activities, autopct='%1.1f%%', explode=explode)
plt.title("Student Activity Distribution")
plt.show()
