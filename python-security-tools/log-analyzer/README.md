# Authentication Log Analyzer

## Project Overview
A Python-based cybersecurity tool that analyzes Linux authentication logs (`auth.log`) to identify login activity and extract IP addresses.

## Features
- Reads authentication logs line by line.
- Counts total log events.
- Identifies failed and successful password authentication attempts.
- Extracts IPv4-like addresses using Regular Expressions.
- Counts IP address occurrences using Python dictionaries.

## Technologies
- Python 3
- Regular Expressions (`re` module)
- File Handling
- Python Dictionaries and Loops

## How to Run

1. Clone or download this repository.
2. Open the project directory.
3. Navigate to the `src` folder.
4. Execute:

```bash
python log_analyzer.py
```

## Learning Objectives
This project demonstrates practical Python programming skills applied to defensive cybersecurity and security log analysis.

## Disclaimer
This tool is intended for educational and defensive cybersecurity purposes. IP frequency alone does not establish malicious activity.
