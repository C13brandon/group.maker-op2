# group.maker-op2

import random

student_list = [
    "Brian", "Brianna", "Carlos", "Daniel", "Emma",
    "Fatima", "Gabriel", "Hannah", "Isaiah", "Jasmine",
    "Kevin", "Lily", "Marcus", "Noah", "Olivia",
    "Priya", "Ryan", "Sofia", "Tyler", "Zoe"
]

blocked_pairs = []

user_choice = input("Do you want to enter exceptions? (yes/no): ").lower()

if user_choice == "yes":
    print("Enter names of two students who CANNOT be together.")
    print("Type 'done' when finished.")

    while True:
        name_a = input("First student name: ")

        if name_a.lower() == "done":
            break

        if name_a not in student_list:
            print("Error: That student is not in the list. Please try again.")
            continue

        name_b = input("Second student name: ")

        if name_b not in student_list:
            print("Error: That student is not in the list. Please try again.")
            continue

        blocked_pairs.append((name_a, name_b))


while True:

    size = int(input("\nHow many students per group? "))

    while True:
        shuffled_students = student_list.copy()
        random.shuffle(shuffled_students)
        group_collection = []

        for index in range(0, len(shuffled_students), size):
            group_collection.append(shuffled_students[index:index+size])

        valid_groups = True
        for grp in group_collection:
            for a, b in blocked_pairs:
                if a in grp and b in grp:
                    valid_groups = False
                    break
            if not valid_groups:
                break

        if valid_groups:
            break

    print("\nFinal Groups:")
    for number, grp in enumerate(group_collection, start=1):
        print(f"Group {number}: {grp}")

    repeat = input("\nDo you want to create another grouping? (yes/no): ").lower()
    if repeat != "yes":
        print("Program ended.")
        break
