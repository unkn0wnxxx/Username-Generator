# Username Wordlist Generator

A Python script for penetration testers and red teamers to generate custom username wordlists from a list of names or usernames.  
It creates common corporate username patterns (and optional extended variants) with customizable suffixes.

## Features

- Generates base patterns like `jdoe`, `doej`, `doe`, `john`, `Doe.John`, `John.Doe`
- Adds suffixes like `123`, `123!` (customizable)
- `--extended` mode adds many common enterprise patterns (`john.doe`, `john_doe`, `j.doe`, `jd`, etc.)
- `--all` applies suffixes to all generated patterns, not just first/last name
- Reads from file or stdin (`-`)
- Handles both multi‑word names (`John Doe`) and single‑word usernames (`jdoe` or `Administrator`)
- Sorted, unique output – no duplicates
- No dependencies – standard Python 3 only

## Usage

### Basic
```bash
python3 username_generator.py --all users.txt > wordlist.txt
