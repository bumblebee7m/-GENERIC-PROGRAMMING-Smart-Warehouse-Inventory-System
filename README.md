# Generic Programming – Smart Warehouse Inventory System

**Student Name:** Owusu Nana Kwarteng

**Index Number:** FOE.41.006.140.25

---

This repository contains the full implementation and solutions for **Case Study Activities 1 & 2** under the Generic Programming module for the Smart Warehouse Inventory System.

## Overview

Modern warehouse and logistics platforms handle diverse categories of goods, ranging from electronic components to bulk stock quantities and batch serial numbers. This repository demonstrates how generic programming concepts in Python (`typing.Generic` and `typing.TypeVar`) eliminate redundant class structures by creating reusable, type-consistent container classes.

---

## Content & Activities

### Activity 1: Generic Storage Class (`trial-warehouse-inventory-system.ipynb`)

* **Focus:** Basic single-item generic container `Storage[T]`.
* **Core Operations:**
* `store(item: T)`: Stores a single item of type `T`.
* `retrieve() -> T`: Returns the stored item.


* **Demonstration Types:** Standard Integer (`int`), String (`str`), and List (`list`).

### Activity 2: Multi-Item Warehouse Inventory System (`generic-warehouse-inventory-system.ipynb`)

* **Focus:** Expanding generic structures to hold multiple items while maintaining generic type consistency (`Inventory[T]`).
* **Core Operations:**
* `store(item: T)`: Appends an item to internal storage.
* `retrieve(index: int) -> T`: Retrieves an item at a specified index.
* `display()`: Outputs the index, data type (`type(item).__name__`), and value of every entry.


* **Demonstration Types:**
* `Inventory[str]` for product names
* `Inventory[int]` for stock quantities
* `Inventory[float]` for unit prices
* `Inventory[list]` for serial number batches



---

## File Structure

```text
GENERIC-PROGRAMMING-Smart-Warehouse-Inventory-System/
├── trial-warehouse-inventory-system.ipynb
├── generic-warehouse-inventory-system.ipynb
└── README.md

```

## Collaborators

* **MatthewCobbinah**
