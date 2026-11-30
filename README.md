
# Student Record and Academic Management System
# Unit 1 Mini Project

students = []
SUBJECT_COUNT = 5


def calculate_average(marks):
    """Calculate average of subject marks."""
    return sum(marks) / len(marks) if marks else 0.0


def calculate_grade(average):
    """Calculate grade based on average marks."""
    if average >= 90:
        return "A+"
    elif average >= 80:
        return "A"
    elif average >= 70:
        return "B+"
    elif average >= 60:
        return "B"
    elif average >= 50:
        return "C"
    elif average >= 40:
        return "D"
    else:
        return "F"


def find_student(roll_no):
    """Find student using roll number."""
    for student in students:
        if student["roll_no"].lower() == roll_no.strip().lower():
            return student
    return None


def read_mark(subject_no):
    """Read and validate subject marks."""
    while True:
        try:
            mark = float(input(
                f"Enter marks for Subject {subject_no} (0-100): "
            ).strip())

            if 0 <= mark <= 100:
                return mark

            print("Error: Marks must be between 0 and 100.")

        except ValueError:
            print("Error: Please enter a valid number.")


def read_percentage():
    """Read and validate attendance."""
    while True:
        try:
            value = float(input("Enter Attendance % (0-100): ").strip())

            if 0 <= value <= 100:
                return value

            print("Error: Attendance must be between 0 and 100.")

        except ValueError:
            print("Error: Please enter a valid number.")


def add_student():
    """Add a new student record."""
    print("\n--- Add Student ---")

    roll_no = input("Enter Roll Number: ").strip()

    if not roll_no:
        print("Error: Roll Number cannot be empty.")
        return

    if find_student(roll_no):
        print("Error: Roll Number already exists.")
        return

    name = input("Enter Name: ").strip()
    department = input("Enter Department: ").strip()
    semester = input("Enter Semester: ").strip()

    if not name or not department or not semester:
        print("Error: Name, Department and Semester cannot be empty.")
        return

    marks = [
        read_mark(i)
        for i in range(1, SUBJECT_COUNT + 1)
    ]

    attendance = read_percentage()

    average = calculate_average(marks)
    grade = calculate_grade(average)

    students.append({
        "roll_no": roll_no,
        "name": name,
        "department": department,
        "semester": semester,
        "marks": marks,
        "attendance": attendance,
        "average": average,
        "grade": grade
    })

    print("Student record added successfully.")
    print(f"Average: {average:.2f} | Grade: {grade}")


def display_student(student):
    """Display one student record."""
    print("\n" + "-" * 45)
    print(f"Roll Number : {student['roll_no']}")
    print(f"Name        : {student['name']}")
    print(f"Department  : {student['department']}")
    print(f"Semester    : {student['semester']}")
    print(f"Marks       : {student['marks']}")
    print(f"Attendance  : {student['attendance']:.2f}%")
    print(f"Average     : {student['average']:.2f}")
    print(f"Grade       : {student['grade']}")
    print("-" * 45)


def display_students():
    """Display all student records."""
    print("\n--- Student Records ---")

    if not students:
        print("No student records found.")
        return

    for student in students:
        student["average"] = calculate_average(student["marks"])
        student["grade"] = calculate_grade(student["average"])
        display_student(student)


def search_student():
    """Search student using roll number."""
    print("\n--- Search Student ---")

    roll_no = input("Enter Roll Number: ").strip()
    student = find_student(roll_no)

    if student:
        student["average"] = calculate_average(student["marks"])
        student["grade"] = calculate_grade(student["average"])
        display_student(student)
    else:
        print("Student record not found.")


def average_marks():
    """Calculate and display average marks."""
    print("\n--- Calculate Average Marks ---")

    roll_no = input("Enter Roll Number: ").strip()
    student = find_student(roll_no)

    if student:
        student["average"] = calculate_average(student["marks"])
        student["grade"] = calculate_grade(student["average"])
        print(f"Average Marks: {student['average']:.2f}")
    else:
        print("Student record not found.")


def display_grade():
    """Calculate and display student's grade."""
    print("\n--- Calculate and Display Grade ---")

    roll_no = input("Enter Roll Number: ").strip()
    student = find_student(roll_no)

    if student:
        student["average"] = calculate_average(student["marks"])
        student["grade"] = calculate_grade(student["average"])
        print(f"Average Marks: {student['average']:.2f}")
        print(f"Grade: {student['grade']}")
    else:
        print("Student record not found.")


def display_menu():
    """Display main menu."""
    print("\n" + "=" * 60)
    print(" STUDENT RECORD AND ACADEMIC MANAGEMENT SYSTEM")
    print("=" * 60)
    print("1. Add Student")
    print("2. Display Student Records")
    print("3. Search Student")
    print("4. Calculate Average Marks")
    print("5. Calculate and Display Grade")
    print("6. Exit")
    print("=" * 60)


def main():
    """Run the menu-driven application."""
    while True:
        display_menu()

        choice = input("Enter your choice (1-6): ").strip()

        if choice == "1":
            add_student()

        elif choice == "2":
            display_students()

        elif choice == "3":
            search_student()

        elif choice == "4":
            average_marks()

        elif choice == "5":
            display_grade()

        elif choice == "6":
            print("Thank you for using the Student Record and Academic Management System.")
            print("Goodbye!")
            break

        else:
            print("Invalid choice. Please enter a number between 1 and 6.")


if __name__ == "__main__":
    main()
