lu-back-end

Python scripts that use the JSONPlaceholder REST API
(https://jsonplaceholder.typicode.com) to gather employee TODO list data.

## api

- 0-gather_data_from_an_API.py: prints an employee's TODO list progress
- 1-export_to_CSV.py: exports an employee's tasks to USER_ID.csv
- 2-export_to_JSON.py: exports an employee's tasks to USER_ID.json
- 3-dictionary_of_list_of_dictionaries.py: exports all employees' tasks to todo_all_employees.json

## Usage

Requires Python 3 and the requests module.

    python3 0-gather_data_from_an_API.py 2
    python3 1-export_to_CSV.py 2
    python3 2-export_to_JSON.py 2
    python3 3-dictionary_of_list_of_dictionaries.py
EOF
