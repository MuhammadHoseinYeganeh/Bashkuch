# Bashkuch (بشکوچ)

Bashkuch is a local command-line password manager written in Python. It allows users to create, manage, search, and store account credentials using encrypted local storage.

The project is inspired by the ancient Persian mythological guardian of treasures.

## Core Architecture & Design

Bashkuch follows a modular, layered design with a focus on separation of concerns.

- **Separation of Concerns:** The user interface, business logic, and data storage responsibilities are organized into separate modules.
- **Account Management:** Active and deleted accounts are managed separately, with unique key tracking to prevent duplicate service and username combinations.
- **Data Persistence:** Account data is stored locally in JSON format and encrypted before being written to disk.

## Key Features

- **Local Data Encryption:** Uses Fernet symmetric encryption from the `cryptography` library to encrypt stored account information.
- **Account Management:** Create, search, edit, delete, and restore saved accounts.
- **Recycle Bin:** Soft-deleted accounts can be restored or permanently deleted.
- **Password Generator:** Generates random passwords using uppercase letters, lowercase letters, digits, and punctuation.
- **Clipboard Integration:** Copies generated passwords to the system clipboard using `pyperclip`.

## Technical Requirements

| Dependency | Purpose |
|---|---|
| Python 3.9+ | Runtime environment |
| cryptography | Data encryption |
| pyperclip | Clipboard integration |

## Installation & Execution

### 1. Clone the repository

```bash
git clone https://github.com/MuhammadHoseinYeganeh/Bashkuch.git
cd Bashkuch
```

### 2. Create and activate a virtual environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

## Roadmap

- [ ] Develop a cross-platform desktop GUI.
- [ ] Improve local storage reliability and data recovery.
- [ ] Introduce password strength analysis.
- [ ] Explore a master-password-based key management system.