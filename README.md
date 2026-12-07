# Week 5 Assignment: Password Generator & Your Own Module

This repository contains the three Python files required for the Week 5 assignment.

## Files

- `password_generator.py`: Generates one 8-character password and one 12-character password using Python's `random` and `string` modules.
- `helpers.py`: Defines `tables_needed()` using `math.ceil()` and `welcome()`. The `if __name__ == "__main__":` guard prints the standalone test only when this file is run directly.
- `main.py`: Imports `helpers` and calls its functions.

## Run the programs

Run each command from this folder:

```bash
python password_generator.py
python main.py
python helpers.py
```

The passwords are random, so their values should change between runs. Their lengths should always be 8 and 12.

Expected output from `main.py`:

```text
Welcome to PLP, Amina!
8
4
```

Expected output from running `helpers.py` directly:

```text
3
```

## Screenshots to submit

Capture two separate runs of `password_generator.py` showing different passwords, one screenshot of `main.py` running, and one screenshot of `helpers.py` running on its own. The screenshots should show the actual program output from your computer.
