# finetech
A simple e-commerce website built using HTML, CSS, and JavaScript with product listing, shopping cart functionality, and contact page.
<!-- ===================== index.html ===================== -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Josh Store</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Josh Store</h1>
        <nav>
            <a href="index.html">Home</a>
            <a href="products.html">Products</a>
            <a href="cart.html">Cart</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <section class="hero">
        <h2>Welcome to My Online Store</h2>
        <p>Buy stylish and affordable items!</p>
    </section>

    <footer>
        <p>© 2026 Josh Store</p>
    </footer>
</body>
</html>


<!-- ===================== products.html ===================== -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Products</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
<header>
    <h1>Products</h1>
    <nav>
        <a href="index.html">Home</a>
        <a href="products.html">Products</a>
        <a href="cart.html">Cart</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<div class="products">
    <div class="card">
        <h3>Shirt</h3>
        <p>₱500</p>
        <button onclick="addToCart('Shirt',500)">Add to Cart</button>
    </div>

    <div class="card">
        <h3>Shoes</h3>
        <p>₱1200</p>
        <button onclick="addToCart('Shoes',1200)">Add to Cart</button>
    </div>
</div>

<script src="script.js"></script>
</body>
</html>


<!-- ===================== cart.html ===================== -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Cart</title>
    <link rel="stylesheet" href="style.css">
</head>
<body onload="loadCart()">
<header>
    <h1>Your Cart</h1>
    <nav>
        <a href="index.html">Home</a>
        <a href="products.html">Products</a>
        <a href="cart.html">Cart</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<ul id="cart-list"></ul>
<p id="total"></p>

<script src="script.js"></script>
</body>
</html>


<!-- ===================== contact.html ===================== -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Contact</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
<header>
    <h1>Contact Us</h1>
    <nav>
        <a href="index.html">Home</a>
        <a href="products.html">Products</a>
        <a href="cart.html">Cart</a>
        <a href="contact.html">Contact</a>
    </nav>
</header>

<p>Email: joshstore@email.com</p>
<p>Phone: 09123456789</p>

</body>
</html>


<!-- ===================== style.css ===================== -->
body {
    font-family: Arial;
    margin: 0;
    background: #f4f4f4;
}

header {
    background: #333;
    color: white;
    padding: 10px;
    text-align: center;
}

nav a {
    color: white;
    margin: 10px;
    text-decoration: none;
}

.hero {
    text-align: center;
    padding: 50px;
}

.products {
    display: flex;
    justify-content: center;
    gap: 20px;
    margin-top: 20px;
}

.card {
    background: white;
    padding: 20px;
    border-radius: 10px;
    text-align: center;
}

button {
    background: green;
    color: white;
    border: none;
    padding: 10px;
    cursor: pointer;
}


<!-- ===================== script.js ===================== -->
function addToCart(name, price) {
    let cart = JSON.parse(localStorage.getItem('cart')) || [];
    cart.push({name, price});
    localStorage.setItem('cart', JSON.stringify(cart));
    alert(name + " added to cart!");
}

function loadCart() {
    let cart = JSON.parse(localStorage.getItem('cart')) || [];
    let list = document.getElementById('cart-list');
    let total = 0;

    cart.forEach(item => {
        let li = document.createElement('li');
        li.textContent = item.name + " - ₱" + item.price;
        list.appendChild(li);
        total += item.price;
    });

    document.getElementById('total').textContent = "Total: ₱" + total;
}
