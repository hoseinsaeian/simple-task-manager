# simple-task-manager
simple-task-manager
tasks = []

def show_tasks():
    if not tasks:
        print("No tasks yet.")
        return

    for i, task in enumerate(tasks, 1):
        status = "✓" if task["done"] else " "
        print(f"{i}. [{status}] {task['title']}")

while True:
    print("\n--- Simple Task Manager ---")
    print("1. Add task")
    print("2. Show tasks")
    print("3. Complete task")
    print("4. Exit")

    choice = input("Choose an option: ")

    if choice == "1":
        title = input("Enter task: ")
        tasks.append({"title": title, "done": False})
        print("Task added!")

    elif choice == "2":
        show_tasks()

    elif choice == "3":
        show_tasks()
        try:
            number = int(input("Enter task number: "))
            tasks[number - 1]["done"] = True
            print("Task completed!")
        except (ValueError, IndexError):
            print("Invalid task number.")

    elif choice == "4":
        print("Goodbye!")
        break

    else:
        print("Invalid option.")
