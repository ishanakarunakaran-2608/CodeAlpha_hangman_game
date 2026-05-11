# CodeAlpha_hangman_game
import random
word_list = ["python", "variable", "syntax", "loop", "function", "string"]
secret_word = random.choice(word_list)
guessed_letters = []
attempts = 6
print("--- Welcome to Python Hangman! ---")
while attempts > 0:
    word = ""
    for letter in secret:
        if letter in guessed:
            word += letter + " "
        else:
            word += "_" 
    print(f"\nWord: {word}")
    print(f"Attempts remaining: {attempts}")
    print(f"Guessed so far: {', '.join(guessed)}")
    if "_" not in word:
        print("Congratulations! You guessed the word!")
        break
    guess = input("Guess a letter: ").lower()
    if len(guess) != 1 or not guess.isalpha():
        print("Please enter a single valid letter.")
        continue
    if guess in guessed_letters:
        print(f"You already guessed '{guess}'. Try again.")
        continue
    guessed.append(guess)
    if guess in secret_word:
        print(f"Nice! '{guess}' is in the word.")
    else:
        attempts -= 1
        print(f"Sorry, '{guess}' is not there.")

# 5. Game Over
if attempts == 0:
    print("\nGame Over!")
    print(f"The word was: {secret_word}")

        