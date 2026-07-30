# Personal Expense Tracker

This is my Project 1 submission for the CloudExify Python Internship 2026 (Month 1).

Name: Amina Ashraf
Registration No: FA24-BSE-067

## What this is

A simple command-line expense tracker built in Python. I made it so you can add your daily expenses, see them all in a table, get a quick summary of how much you're spending per category, filter down to just one category, and delete an expense if you added something by mistake. Everything gets saved to a text file so your data is still there the next time you run it.

## How to run it

You just need Python 3 installed. Then from inside this folder, run:

```
python expense_tracker.py
```

You'll see a menu with options 1 to 7 — just type the number of what you want to do and press enter.

## Features

- Add an expense (description, amount, category)
- View all expenses in a neat table with the total at the bottom
- See a category-wise summary with percentages
- Filter expenses by a specific category
- Delete an expense using its ID (it asks for confirmation first)
- Saves everything to `expenses.txt` and loads it back automatically when you restart
- Handles bad input, like entering letters instead of numbers, without crashing

## Files in this repo

- `expense_tracker.py` – the actual program
- `expenses.txt` – sample data that gets created/updated when you run the app
- `screenshots/` – a few screenshots of the app running (adding an expense, viewing the list, category summary, and filtering by category)

## A note on the code

I kept it simple and function-based rather than using classes, since this is a Month 1 project and the main goal was to practice functions, loops, dictionaries, and file handling.
