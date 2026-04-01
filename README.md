## Project Statement

---

### Build a **Book Inventory REST API** using Node.js, Express, and MySQL

You are hired as a backend developer for a small independent bookstore. The store wants to digitize their inventory system. Your task is to build a REST API that allows the staff to **manage their book collection** — add new books, view available stock, update details, and remove books that are no longer carried.

---

### What You Need to Build

Design and implement a fully working REST API with the following capabilities:

**Core endpoints your API must support:**

- Fetch all books in the inventory
- Fetch a single book by its ID
- Add a new book to the inventory
- Update the details of an existing book
- Delete a book from the inventory

**Your API must also handle:**

- Proper HTTP status codes for every response — success, not found, bad input
- A meaningful error response when a book ID does not exist


---

### Project Structure to Follow

```
bookstore-api/
├── .env
├── index.js
├── db/
│   └── pool.js
├── dao/
│   └── bookDAO.js
└── routes/
    └── bookRoutes.js
```

---

### Constraints

- Use **Express.js** for routing
- Use **mysql2** with the Promise API for database access
- Follow the **DAO pattern** — no SQL inside route handlers
- Use **dotenv** for all database credentials
- All responses must be in **JSON format**

---
