# Day 29 — Password Manager GUI

## Preview

![My Password Manager — generate and store passwords](preview.png)

## Project

A Tkinter-based password manager. Enter a website and email, generate a secure random password with one click, and save the credentials to a local file. Search any saved website to retrieve its stored email and password.

## Features

- Generates strong random passwords (letters, numbers, symbols)
- Auto-copies the generated password to clipboard
- Saves website, email, and password to `data.json`
- Search a saved website to look up its email and password
- Error handling for missing/empty data files and websites that aren't found

## How to Run

```bash
python main.py
```

## Concepts Practiced

- Tkinter GUI layout with `.grid()`
- Random password generation with `random` module
- Reading and writing JSON data with the `json` module
- Exception handling (`try`/`except`) for file and lookup errors
- `pyperclip` for clipboard access
