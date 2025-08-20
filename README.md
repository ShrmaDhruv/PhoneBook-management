# Phonebook Management System 📖📱

## 📌 Overview

The **Phonebook Management System** is a **console-based C++
application** designed to manage and organize contact information
efficiently. It provides both **Admin** and **User modes**, allowing
operations such as adding, deleting, updating, searching, and displaying
contacts. Data is stored persistently using text files and managed
internally with a **Binary Search Tree (BST)** for efficient lookups.

------------------------------------------------------------------------

## 🚀 Features

-   🔐 **Login System** -- Separate access for **Admin** and **User**\
-   👨‍💼 **Admin Features**
    -   Add single or bulk contacts\
    -   Update or delete existing contacts\
    -   Search contacts by **name** or **state**\
    -   Prevents **duplicate entries** by phone number\
-   🙋 **User Features**
    -   View entire phonebook\
    -   Search contacts by **name** or **state**\
-   📂 **File Handling** -- All contact data is saved in `phonebook.txt`
    for persistence\
-   ⚡ **Sorting & Searching** -- Uses **merge sort** and **BST
    traversal** for optimized data management

------------------------------------------------------------------------

## 🛠️ Tech Stack

-   **Language:** C++\
-   **Concepts Used:** File Handling, Binary Search Trees (BST), Merge
    Sort, Input Validation, Stack-based undo\
-   **Platform:** Console-based (Windows)

------------------------------------------------------------------------

## 📂 Project Structure

    ├── main.cpp             # Main source code
    ├── phonebook.txt        # Stores all contact details