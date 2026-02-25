<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Library Admin Dashboard</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    background: #f4f6f9;
}

.sidebar {
    width: 220px;
    height: 100vh;
    background: #2c3e50;
    color: white;
    position: fixed;
}

.sidebar h2 {
    text-align: center;
    padding: 20px;
}

.sidebar a {
    display: block;
    padding: 12px;
    color: white;
    text-decoration: none;
}

.sidebar a:hover {
    background: #34495e;
}

.main {
    margin-left: 220px;
    padding: 20px;
}

.cards {
    display: flex;
    gap: 15px;
}

.card {
    flex: 1;
    padding: 20px;
    color: white;
    border-radius: 8px;
}

.blue { background: #3498db; }
.green { background: #2ecc71; }
.orange { background: #e67e22; }

.form-group {
    margin: 10px 0;
}

input {
    padding: 8px;
    width: 200px;
}

button {
    padding: 8px 12px;
    border: none;
    background: #3498db;
    color: white;
    cursor: pointer;
}

button.delete {
    background: red;
}


table {
    width: 100%;
    margin-top: 20px;
    border-collapse: collapse;
    background: white;
}

th, td {
    padding: 10px;
    border: 1px solid #ddd;
}

th {
    background: #2c3e50;
    color: white;
}
</style>
</head>
<body>

<div class="sidebar">
    <h2>Admin Panel</h2>
    <a href="#">Dashboard</a>
    <a href="#">Manage Books</a>
</div>

<div class="main">

<h1>Library Admin Dashboard</h1>

<div class="cards">
    <div class="card blue">
        <h3>Total Books</h3>
        <p id="totalBooks">0</p>
    </div>

    <div class="card green">
        <h3>Available Books</h3>
        <p id="availableBooks">0</p>
    </div>

    <div class="card orange">
        <h3>Borrowed Books</h3>
        <p id="borrowedBooks">0</p>
    </div>
</div>

<hr>

<h2>Add Book</h2>

<div class="form-group">
    <input type="text" id="title" placeholder="Book Title">
    <input type="text" id="author" placeholder="Author">
    <select id="status">
        <option>Available</option>
        <option>Borrowed</option>
    </select>
    <button onclick="addBook()">Add Book</button>
</div>

<!-- Search -->
<h2>Search Book</h2>

<input type="text" id="search" placeholder="Search title..." onkeyup="searchBook()">

<!-- Table -->
<table>
    <thead>
        <tr>
            <th>Title</th>
            <th>Author</th>
            <th>Status</th>
            <th>Action</th>
        </tr>
    </thead>
    <tbody id="bookTable"></tbody>
</table>

</div>

<script>

// Book Array
let books = [
    {title: "natnat the boldstar", author: "Zel", status: "Available"},
    {title: "yahuhur", author: "Chan", status: "Borrowed"}
];

// Display Books
function displayBooks(list = books)
{
    const table = document.getElementById("bookTable");
    table.innerHTML = "";

    list.forEach((book, index) =>
    {
        table.innerHTML += `
            <tr>
                <td>${book.title}</td>
                <td>${book.author}</td>
                <td>${book.status}</td>
                <td>
                    <button class="delete" onclick="deleteBook(${index})">
                        Delete
                    </button>
                </td>
            </tr>
        `;
    });

    updateDashboard();
}

// Add Book
function addBook()
{
    const title = document.getElementById("title").value;
    const author = document.getElementById("author").value;
    const status = document.getElementById("status").value;

    if(title === "" || author === "")
    {
        alert("Please fill all fields");
        return;
    }

    books.push({title, author, status});

    displayBooks();

    document.getElementById("title").value = "";
    document.getElementById("author").value = "";
}

// Delete Book
function deleteBook(index)
{
    books.splice(index, 1);
    displayBooks();
}

// Search Book
function searchBook()
{
    const keyword = document.getElementById("search").value.toLowerCase();

    const filtered = books.filter(book =>
        book.title.toLowerCase().includes(keyword)
    );

    displayBooks(filtered);
}

// Update Dashboard
function updateDashboard()
{
    document.getElementById("totalBooks").innerText = books.length;

    const available = books.filter(b => b.status === "Available").length;
    const borrowed = books.filter(b => b.status === "Borrowed").length;

    document.getElementById("availableBooks").innerText = available;
    document.getElementById("borrowedBooks").innerText = borrowed;
}

// Load
displayBooks();

</script>

</body>
</html>
