
HTML Structureindex.HTML
<!DOCTYPE html>
<html>
<head>
    <title>fud</title>
    <link rel="stylesheet" type="text/css" href="css/style.css">
</head>
<body>
    <nav>
        <ul>
            <li><a href="index.html">Home</a></li>
            <li><a href="menu.html">Menu</a></li>
        </ul>
    </nav>
    <header>
        <h1>fud</h1>
    </header>
    <section id="about">
        <h2>we sell food and drinks</h2>
        <p>muiz place</p>
    </section>
    <section id="contact">
        <h2>08057701445</h2>
        <p>4,fatiregun street ebute metta lagos</p>
    </section>
    <footer>
        <p>&copy; fud</p>
    </footer>
    <script src="js/script.js"></script>
</body>
</html>


menu.html
<!DOCTYPE html>
<html>
<head>
    <title>Menu - fud</title>
    <link rel="stylesheet" type="text/css" href="css/style.css">
</head>
<body>
    <nav>
        <ul>
            <li><a href="index.html">Home</a></li>
            <li><a href="menu.html">Menu</a></li>
        </ul>
    </nav>
    <section id="Garlic Bread Chicken Wings Spring Rolls Nacho Jollof Rice Egusi Soup Pounded Yam Suya Puffed Rice Moi Moi Pepper Soup Banga Soup Agege Bread</section>">
        <h2>Food Items</h2>
        <div class=" breakfast‚ lunch‚ and dinner">
        </div>
    </section>
    <section id="drinks">
        <h2>Coca-Cola Pepsi Sprite Fanta Cream Soda Fruit Sodas Dr. Pepper Mountain Dew Root Beer Ginger Ale Sierra Mist</h2>
        <div class="soft drinks, menu-cards, and beverages">
        </div>
    </section>
    <footer>
        <p>&copy; fud</p>
    </footer>
    <script src="js/script.js"></script>
</body>
</html>


CSS Styling (in css/style.css)
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
}

nav ul {
    list-style: none;
    background-color: #333;
    color: #fff;
    padding: 1em;
    text-align: center;
}

nav ul li {
    display: inline;
    margin-right: 20px;
}

nav a {
    color: #fff;
    text-decoration: none;
}

.menu-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.menu-item {
    background-color: #f0f0f0;
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}


JavaScript (in js/script.js)
// Toggle mobile menu
document.addEventListener('DOMContentLoaded', () => {
    const navToggle = document.createElement('button');
    navToggle.textContent = 'Menu';
    document.querySelector('nav').appendChild(navToggle);

    navToggle.addEventListener('click', () => {
        document.querySelector('nav ul').classList.toggle('show');
    });
});
