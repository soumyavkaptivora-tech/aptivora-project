# 🛒 Smart Inventory Management System

A simple yet practical **Inventory & Billing System** built using **Core Python** and **SQLite3**.  
This project demonstrates **OOP concepts, functions, SQL integration, error handling, and modular coding** – all without using external libraries.  

---

******#Features

- **Role-Based Authentication**
  - **Admin** → Manage products, suppliers, reports.
  - **Staff** → Limited access (only sales & billing).

- **Product Management**
  - Add, update, delete, and search products.
  - Restricted to **5 product categories** (Grocery, Electronics, Clothing, Medicine, Stationery).
  - Automatic product code generation (`P001`, `P002`...).

-  **Sales & Billing**
  - Record new sales with invoices.
  - Auto-invoice generator (`INV001`, `INV002`...).
  - Saves invoice as `.txt` file.

- **Reports**
  - Total stock value.
  - Daily & monthly sales summary.
  - Best-selling products.
  - Low-stock & expiry alerts.

- **Database Integration**
  - SQLite database with **foreign keys**.
  - Tables: `users`, `products`, `suppliers`, `sales`.
  - Data integrity ensured.

-  **Error Handling & Validation**
  - Valid date entry (`YYYY-MM-DD` format).
  - Quantity & price must be numbers.
  - Handles invalid menu input gracefully.

---


