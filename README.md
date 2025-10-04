# student-study-helper
# 📚 Student Study Helper - First Semester Python Project
# Author: Karan
# Simple CLI app to track subjects, topics, and study sessions.

# =============================
# 1️⃣ Helper Functions
# =============================

def show_menu():
    print("\n===== 📚 Student Study Helper =====")
    print("1. Add Subject")
    print("2. Add Topic")
    print("3. Mark Study Session")
    print("4. View Progress")
    print("5. Exit")


def load_data():
    """Load data from text file"""
    try:
        with open("data.txt", "r") as f:
            return [line.strip() for line in f.readlines()]
    except FileNotFoundError:
        return []


def save_data(data):
    """Save data to text file"""
    with open("data.txt", "w") as f:
        for line in data:
            f.write(line + "\n")


# =============================
# 2️⃣ Core Functionalities
# =============================

def add_subject(data):
    subject = input("Enter subject name: ").strip()
    if any(line.startswith(subject + ":") for line in data):
        print("⚠️ Subject already exists.")
        return
    data.append(f"{subject}:")
    save_data(data)
    print(f"✅ Subject '{subject}' added.")


def add_topic(data):
    subject = input("Enter subject name: ").strip()
    topic = input("Enter topic name: ").strip()

    for i in range(len(data)):
        if data[i].startswith(subject + ":"):
            if topic in data[i]:
                print("⚠️ Topic already exists under this subject.")
                return
            data[i] += f" {topic}-0sessions,"
            save_data(data)
            print(f"📌 Topic '{topic}' added under {subject}.")
            return

    print("❌ Subject not found. Please add the subject first.")


def mark_study(data):
    subject = input("Enter subject name: ").strip()
    topic = input("Enter topic name: ").strip()

    for i in range(len(data)):
        if data[i].startswith(subject + ":"):
            parts = data[i].split(",")
            for j in range(len(parts)):
                if topic in parts[j]:
                    # Extract session count and increment
                    try:
                        name, count = parts[j].split("-")
                        sessions = int(count.replace("sessions", "")) + 1
                        parts[j] = f"{name}-{sessions}sessions"
                        data[i] = ",".join(parts)
                        save_data(data)
                        print(f"✅ 1 study session marked for '{topic}'. Total sessions: {sessions}")
                        return
                    except ValueError:
                        pass
            print("❌ Topic not found under this subject.")
            return

    print("❌ Subject not found.")


def view_progress(data):
    print("\n===== 📝 Study Progress =====")
    if not data:
        print("No data found yet. Start by adding subjects and topics!")
        return

    for line in data:
        print(line)


# =============================
# 3️⃣ Main Program Loop
# =============================

def main():
    print("👋 Welcome to Student Study Helper!")
    data = load_data()

    while True:
        show_menu()
        choice = input("Choose an option (1-5): ").strip()

        if choice == "1":
            add_subject(data)
        elif choice == "2":
            add_topic(data)
        elif choice == "3":
            mark_study(data)
        elif choice == "4":
            view_progress(data)
        elif choice == "5":
            print("👋 Goodbye! Keep learning every day ✨")
            break
        else:
            print("❌ Invalid choice. Please try again.")


# =============================
# 4️⃣ Run Program
# =============================

if __name__ == "__main__":
    main()

