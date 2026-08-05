# Generic Programming – Smart Warehouse Inventory System

**Student Name:** Owusu Nana Kwarteng

**Index Number:** FOE.41.006.140.25

---

This repository contains the solution for **Case Study Activity 1: TRIAL**. It demonstrates the concept of Generic Programming in Python using type hints (`Generic` and `TypeVar`).

## Overview

The activity requires building a generic container class, `Storage[T]`, capable of storing and retrieving a single item of any data type without restricting the class to a specific concrete type.

### Class Structure: `Storage[T]`

* **`store(item: T)`**: Accepts and stores a single item of type `T`.
* **`retrieve() -> T`**: Returns the currently stored item.

## Demonstration Types

The implementation demonstrates storage and retrieval across three distinct data types:

1. **Integer** (`Storage[int]`)
2. **String** (`Storage[str]`)
3. **List** (`Storage[list]`)

## File Structure

* `trial-warehouse-inventory-system.ipynb`: Jupyter Notebook containing the class implementation and demonstration test cases.
