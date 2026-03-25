import json
import os

FILE_NAME = "students.json"

# Load data from file
def load_data():
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, "r") as file:
            return json.load(file)
    return []

# Save data to file
def save_data(students):
    with open(FILE_NAME, "w") as file:
        json.dump(students, file, indent=4)

# Add student
def add_student(students):
    name = input("Enter student name: ")
    roll = input("Enter roll number: ")
    dept = input("Enter department: ")
    
    student = {
        "name": name,
        "roll": roll,
        "department": dept
    }
    
    students.append(student)
    save_data(students)
    print("✅ Student added successfully!")

# View all students
def view_students(students):
    if not students:
        print("No students found.")
        return
    
    print("\n--- Student List ---")
    for i, student in enumerate(students, start=1):
        print(f"{i}. Name: {student['name']}, Roll: {student['roll']}, Dept: {student['department']}")

# Search student
def search_student(students):
    roll = input("Enter roll number to search: ")
    
    for student in students:
        if student["roll"] == roll:
            print("🎯 Student Found:")
            print(student)
            return
    print("❌ Student not found.")

# Update student
def update_student(students):
    roll = input("Enter roll number to update: ")
    
    for student in students:
        if student["roll"] == roll:
            student["name"] = input("Enter new name: ")
            student["department"] = input("Enter new department: ")
            save_data(students)
            print("✅ Student updated!")
            return
    print("❌ Student not found.")

# Delete student
def delete_student(students):
    roll = input("Enter roll number to delete: ")
    
    for student in students:
        if student["roll"] == roll:
            students.remove(student)
            save_data(students)
            print("🗑️ Student deleted!")
            return
    print("❌ Student not found.")

# Main menu
def main():
    students = load_data()
    
    while True:
        print("\n===== Student Management System =====")
        print("1. Add Student")
        print("2. View Students")
        print("3. Search Student")
        print("4. Update Student")
        print("5. Delete Student")
        print("6. Exit")
        
        choice = input("Enter your choice: ")
        
        if choice == "1":
            add_student(students)
        elif choice == "2":
            view_students(students)
        elif choice == "3":
            search_student(students)
        elif choice == "4":
            update_student(students)
        elif choice == "5":
            delete_student(students)
        elif choice == "6":
            print("👋 Exiting program...")
            break
        else:
            print("⚠️ Invalid choice! Try again.")

if __name__ == "__main__":
    main()
