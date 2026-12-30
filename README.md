# Simple Log Analyzer
#### Video Demo:  https://youtu.be/Kt4q_147ZnY?feature=shared
#### Description:

This is a Python-based command-line tool designed for use in a cybersecurity and IT environment. The tool reads and analyzes security log files, storing the data in a structured database to quickly identify potential threats, such as brute-force attacks. The purpose of this tool is to automate a crucial task for a Security Operations Center (SOC) analyst by providing a simple and efficient way to analyze log data.

Key Features
Log Ingestion: Reads and parses log entries from a plain text file with a consistent, predefined format.

Data Storage: Stores all parsed log data in a local SQLite database (logs.db) for efficient querying.

Suspicious Activity Detection: Analyzes the database for patterns indicative of a brute-force attack (repeated failed login attempts from a single IP address).

Command-Line Interface (CLI): Provides a clean, user-friendly interface using argparse to run the tool's functions.

Formatted Reports: Generates a clear, easy-to-read report of all detected suspicious activities.

## Try it with the sample log

From the repository directory, run these commands with Python 3. The script uses only the Python standard library.

```sh
python Final_project.py --load security.log
python Final_project.py --check
```

On a fresh run, the first command loads eight synthetic entries into a local `logs.db` database. The second command reports `192.0.2.10` with four failed login attempts. The report includes only IP addresses with more than three failed logins.

Each sample line uses the format `[YYYY-MM-DD HH:MM:SS] IPv4 EVENT_TYPE message`. Loading the same file again appends duplicate entries, so run the demo once per fresh database for the expected counts.

## Project structure

- `Final_project.py` is the command-line script.
- `security.log` contains synthetic events for the demo.
- `logs.db` is the local SQLite database created by the load command.
- `README.md` is this documentation.

Challenges and Learning
The primary challenge in this project was creating a robust regular expression to accurately parse every line of the log file, especially when dealing with the various data types (timestamps, IPs, and messages).

Regular Expressions (re): The project required a deep dive into re to create a single pattern that could handle all log entries.

Database Integration (sqlite3): Learning to seamlessly integrate a Python script with an SQLite database was a key learning experience, particularly in correctly structuring SQL commands for data insertion and querying.

Argument Handling (argparse): Designing a clean and intuitive command-line interface was a new skill that proved to be a valuable part of the project.

This project was a great way to apply the fundamental concepts of CS50x to a practical and highly relevant cybersecurity problem.
