# Physical Budget Planner with Data Analytics & Visualization
# Business Project using Pandas

import pandas as pd
import matplotlib.pyplot as plt
import datetime

def get_income():
    return float(input("Enter your monthly income: $"))

def get_budget_data():
    categories = []
    planned = []

    print("\nEnter budget categories (type 'done' to finish):")
    while True:
        name = input("Category name: ")
        if name.lower() == "done":
            break
        amount = float(input(f"Planned amount for {name}: $"))
        categories.append(name)
        planned.append(amount)

    df = pd.DataFrame({
        "Category": categories,
        "Planned Amount": planned
    })
    return df

def analyze_budget(df, income):
    total_budgeted = df["Planned Amount"].sum()
    remaining = income - total_budgeted
    df["Percentage of Income"] = (df["Planned Amount"] / income) * 100
    return total_budgeted, remaining, df

def create_visuals(df):
    # Bar Chart
    plt.figure()
    plt.bar(df["Category"], df["Planned Amount"])
    plt.title("Planned Budget by Category")
    plt.xlabel("Category")
    plt.ylabel("Amount ($)")
    plt.xticks(rotation=45)
    plt.tight_layout()
    plt.show()

    # Pie Chart
    plt.figure()
    plt.pie(df["Planned Amount"], labels=df["Category"], autopct='%1.1f%%')
    plt.title("Budget Distribution")
    plt.show()

def generate_physical_planner(df, income, total, remaining):
    date = datetime.date.today()
    lines = []

    lines.append("PHYSICAL MONTHLY BUDGET PLANNER")
    lines.append(f"Date Created: {date}")
    lines.append("=" * 45)
    lines.append(f"Monthly Income: ${income:.2f}")
    lines.append("")
    lines.append("BUDGET CATEGORIES")
    lines.append("-" * 45)

    for _, row in df.iterrows():
        lines.append(
            f"{row['Category']:<20} | Planned: ${row['Planned Amount']:>7.2f}"
        )

    lines.append("-" * 45)
    lines.append(f"Total Budgeted: ${total:.2f}")
    lines.append(f"Remaining Money: ${remaining:.2f}")
    lines.append("")

    lines.append("ACTUAL SPENDING (Fill In)")
    lines.append("-" * 45)
    for category in df["Category"]:
        lines.append(f"{category:<20} | Spent: __________")

    return lines

def save_planner(lines):
    filename = "physical_budget_planner.txt"
    with open(filename, "w") as file:
        for line in lines:
            file.write(line + "\n")
    print(f"\nPlanner saved as '{filename}' (print for physical use).")

def main():
    print("Welcome to the Data Analytics Budget Planner\n")

    income = get_income()
    budget_df = get_budget_data()

    total, remaining, budget_df = analyze_budget(budget_df, income)

    print("\nBudget Data Analysis:")
    print(budget_df)

    create_visuals(budget_df)

    planner = generate_physical_planner(budget_df, income, total, remaining)
    save_planner(planner)

    print("\nSummary:")
    print(f"Income: ${income:.2f}")
    print(f"Total Budgeted: ${total:.2f}")
    print(f"Remaining: ${remaining:.2f}")

    if remaining < 0:
        print("⚠️ Over budget!")
    else:
        print("✅ Budget balanced.")

main()
