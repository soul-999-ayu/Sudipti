# 📚 Digital Library – E-Book Manager

A simple, client-side **Digital Library Manager** built using **HTML, CSS, and vanilla JavaScript**. It allows users to manage a collection of books with the ability to link titles directly to external resources (PDFs, e-books, or websites).

![App Screenshot](images/image.png)

---

## ✨ Features

- **Add New Books:** Input fields for Title, Author, Published Year, and a **Direct Link** (URL).
- **Click-to-Open:** Clicking a book title instantly opens the saved link in a new tab.
- **Persistent Storage:** Uses browser **`localStorage`** so data remains saved even after refreshing or closing the browser.
- **Real-time Search:** Filter books instantly by Title or Author name.
- **Delete Functionality:** Remove individual books from the list.
- **Responsive Design:** Clean interface that adapts to different screen sizes.

---

## 🛠️ Technologies Used

- **HTML5:** Page structure and forms.
- **CSS3:** Styling, grid/flex layouts, and responsive design.
- **JavaScript (ES6):** DOM manipulation, Event handling, and LocalStorage logic.

---

## 🚀 How to Use

1. **Download:** Save the code as an `index.html` file.
2. **Open:** Double-click `index.html` to open it in any modern web browser.
3. **Add Data:** Fill in the form at the top and click "Add Book".
4. **Access Link:** Click the **blue underlined title** in the list to open the book link.

---

## 💻 Key Functions Explained

| Function Name | Description |
| :--- | :--- |
| `addBook()` | Captures form data, validates inputs, pushes the object to the `books` array, and saves to LocalStorage. |
| `loadBooks()` | Fetches data from LocalStorage, renders the HTML table rows, and attaches the click event to the title. |
| `openBookLink(link)` | Accepts a URL string and opens it in a new tab using `window.open(link, '_blank')`. |
| `deleteBook(index)` | Removes the item at the specific index from the array and updates LocalStorage. |
| `searchBooks()` | Loops through table rows and toggles visibility (`display: none`) based on the search query. |

---

## 💾 Data Structure

The application stores data in the browser's LocalStorage as a JSON string under the key `"books"`.

**Example JSON Data:**

```json
[
  {
    "title": "The Alchemist",
    "author": "Paulo Coelho",
    "year": "1988",
    "link": "[https://example.com/alchemist.pdf](https://example.com/alchemist.pdf)"
  },
  {
    "title": "Clean Code",
    "author": "Robert C. Martin",
    "year": "2008",
    "link": "[https://example.com/clean-code.pdf](https://example.com/clean-code.pdf)"
  }
]
```
---
## 📄 License

This project is open-source and available for personal or educational use.