# Periodic Table Database

A command-line project for querying and displaying chemical element information from a relational database.

## Contents
- `periodic_table.sql`: database schema and seed data.
- `element.sh`: shell script for looking up an element by atomic number, symbol, or name.
- `helper.txt`: supporting project notes.

## Requirements
- PostgreSQL
- Bash

## Usage
1. Create the database and load `periodic_table.sql`.
2. Make the script executable: `chmod +x element.sh`.
3. Run: `./element.sh <atomic_number|symbol|name>`.

The project is intended as a practical exercise in SQL queries and shell scripting.