
-[-0p'o
'pimport random

def choose_difficulty():
    print("\n--- Choose Difficulty ---")
    print("1. Easy   (1–50,   10 attempts)")
    print("2. Medium (1–100,  7 attempts)")
    print("3. Hard   (1–500,  8 attempts)")

    choice = input("Enter 1, 2, or 3: ").strip()
    if choice == "1":
        return 50, 10
    elif choice == "3":
        return 500, 8
    return 100, 7  # Default to Medium

def play_game():
    print("🎯NUMBER GUESSING GAME 🎯")
    while True:m.randint(1, max_num)
        print(f"\nI've picked a number between 1 and {max_num}. You have {max_attempts} attempts!")

        for attempt in range(1, max_attempts + 1):
            try:
            print(f"\n💀 Out of attempts! The secret number was {secret}.")

        if input("\nPlay again? (y/n): ").strip().lower() != "y":
            print("Thanks for playing! 👋")
            break

if __name__ == "__main__":
    play_game()
