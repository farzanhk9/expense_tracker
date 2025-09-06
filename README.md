import json
from datetime import date

FILENAME = "expenses.json"

def load_data():
    try:
        with open(FILENAME, "r") as f:
            return json.load(f)
    except FileNotFoundError:
        return {}

def save_data(data):
    with open(FILENAME, "w") as f:
        json.dump(data, f, indent=4)

def add_expense():
    data = load_data()
    today = str(date.today())

    category = input("Enter category (Food, Transport, Shopping, etc.): ")
    amount = float(input("Enter amount: "))

    if today not in data:
        data[today] = []
    data[today].append({"category": category, "amount": amount})

    save_data(data)
    print("✅ Expense saved!")

def show_today():
    data = load_data()
    today = str(date.today())

    if today not in data or not data[today]:
        print("📭 No expenses for today.")
        return

    total = sum(item["amount"] for item in data[today])
    print(f"\n📅 {today} - Total: {total}")
    for i, item in enumerate(data[today], 1):
        print(f"{i}. {item['category']} - {item['amount']}")

def show_all():
    data = load_data()
    if not data:
        print("📭 No expenses recorded yet.")
        return

    print("\n=== ALL EXPENSES ===")
    for day, items in data.items():
        total = sum(item["amount"] for item in items)
        print(f"\n📅 {day} - Total: {total}")
        for i, item in enumerate(items, 1):
            print(f"   {i}. {item['category']} - {item['amount']}")

def menu():
    while True:
        print("\n==== EXPENSE TRACKER ====")
        print("1. Add expense")
        print("2. Show today’s expenses")
        print("3. Show all expenses")
        print("4. Exit")

        choice = input("Choose: ")
        if choice == "1":
            add_expense()
        elif choice == "2":
            show_today()
        elif choice == "3":
            show_all()
        elif choice == "4":
            break
        else:
            print("⚠️ Invalid choice!")

if __name__ == "__main__":
    menu()

