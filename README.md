# Survey Feedback Analyzer

A text-based Python program that collects, cleans and analyzes survey feedback. Built for Module End Assignment 4: Python Fundamentals.

## Features

- Starts with 10 preloaded feedback entries stored in a dictionary of lists
- Accepts new feedback from the user, with rating validation (1–5)
- Cleans text by removing punctuation (`. , ! ?`) and extra spaces, and converting to lowercase
- Counts the feedbacks containing a given word (e.g. "good", "poor", "excellent")
- Shows the average rating, the longest comment and all unique words
- Sorts entries by rating, highest to lowest (optional task)

## Concepts Used

Dictionaries, lists, sets, loops, conditionals, string methods, user-defined functions, `zip()` and `sorted()`.


## Sample Results (preloaded data only)

| Measure | Result |
|---|---|
| Feedbacks containing "good" | 3 |
| Feedbacks containing "poor" | 2 |
| Feedbacks containing "excellent" | 1 |
| Average rating | 3.40 |
| Longest comment | Kiran, 7 words |
