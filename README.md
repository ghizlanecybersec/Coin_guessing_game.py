import random

print("Welcome to the coin guessing game!")

#اختيار الطريقة
choice = input("Choose a method to toss the coin:\n1. Using random.random()\n2. Using random.randint(0, 1)\n")

#اختيار اللاعب (heads or tails)
guess = input("Enter your guess (heads or tails):\n").lower()

#توليد النتيجة حسب الطريقة المختارة
if choice == "1":
    coin = random.random()
    if coin < 0.5:
        result = "heads"
    else:
        result = "tails"

elif choice == "2":
    coin = random.randint(0, 1)
    if coin == 0:
        result = "heads"
    else:
        result = "tails"
else:
    print("Invalid choice.")
    result = None

#مقارنة التخمين بالنتيجة
if result:
    print("The coin landed on:", result)
    if guess == result:
        print("You win!")
    else:
        print("Try again!") ```markdown
🎮 Coin Guessing Game

A simple Python game that lets the user guess the result of a coin toss.

---

📌 Description

This is a beginner-friendly Python project where the user:

- Chooses a method to simulate the coin toss:
  - Using `random.random()`
  - Using `random.randint(0, 1)`
- Enters their guess: `heads` or `tails`
- The program tells the user if they guessed right or not.

---

💡 What I Learned

- How to use the *random module*
- Working with *if/else statements*
- Taking *user input*
- Comparing values and using *logical operators*
- Building basic *Python programs*

---

▶️ How to Run

1. Make sure you have *Python 3* installed.
2. Run the script using your terminal or any Python IDE:

```bash
python coin_guessing_game.py
```

---

📁 Files

- `coin_guessing_game.py` → main Python script

---

👩‍💻 Author

*Ghizlane* – Self-taught cybersecurity learner on a journey to become a professional in Penetration Testing.

---

📫 Contact

For any questions or feedback:  
📧 ghizlanecybersec@gmail.com
