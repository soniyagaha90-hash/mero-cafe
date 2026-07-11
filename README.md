 <h1> hi i want to introduce my business </h1>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Coffee House</title>

    <style>
        *{
            margin:0;
            padding:0;
            box-sizing:border-box;
            font-family:Arial, sans-serif;
        }

        body{
            background:#f8f4ef;
            color:#333;
        }

        header{
            background:#4b2e2e;
            color:white;
            padding:20px;
            text-align:center;
        }

        nav{
            background:#6f4e37;
            padding:10px;
            text-align:center;
        }

        nav a{
            color:white;
            text-decoration:none;
            margin:0 15px;
            font-weight:bold;
        }

        .hero{
            height:400px;
            background:url("https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=1200") center/cover;
            display:flex;
            justify-content:center;
            align-items:center;
            color:white;
            text-align:center;
        }

        .hero h1{
            font-size:50px;
            background:rgba(0,0,0,0.5);
            padding:20px;
            border-radius:10px;
        }

        section{
            padding:40px 20px;
            text-align:center;
        }

        .menu{
            display:flex;
            justify-content:center;
            gap:20px;
            flex-wrap:wrap;
        }

        .card{
            background:white;
            width:250px;
            padding:20px;
            border-radius:10px;
            box-shadow:0 4px 10px rgba(0,0,0,0.2);
        }

        .card h3{
            margin-bottom:10px;
        }

        footer{
            background:#4b2e2e;
            color:white;
            text-align:center;
            padding:20px;
            margin-top:20px;
        }

        button{
            padding:10px 20px;
            border:none;
            background:#6f4e37;
            color:white;
            border-radius:5px;
            cursor:pointer;
            margin-top:15px;
        }

        button:hover{
            background:#4b2e2e;
        }
    </style>
</head>
<body>

<header>
    <h1>☕ Coffee House</h1>
    <p>Fresh Coffee • Fresh Mood</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#menu">Menu</a>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
</nav>

<div class="hero">
    <h1>Welcome to Coffee House</h1>
</div>

<section id="menu">
    <h2>Our Menu</h2>
    <br>
    <div class="menu">
        <div class="card">
            <h3>Espresso</h3>
            <p>Rich and bold coffee.</p>
            <h4>$3.50</h4>
        </div>

        <div class="card">
            <h3>Cappuccino</h3>
            <p>Espresso with steamed milk.</p>
            <h4>$4.50</h4>
        </div>

        <div class="card">
            <h3>Latte</h3>
            <p>Smooth and creamy.</p>
            <h4>$5.00</h4>
        </div>
    </div>
</section>

<section id="about">
    <h2>About Us</h2>
    <br>
    <p>
        We serve freshly brewed coffee made from premium beans.
        Enjoy a cozy atmosphere with delicious drinks and snacks.
    </p>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <br>
    <p>Email: info@coffeehouse.com</p>
    <p>Phone: +1 234 567 890</p>
    <button onclick="alert('Thanks for visiting Coffee House!')">
        Order Now
    </button>
</section>

<footer>
    <p>&copy; 2026 Coffee House. All Rights Reserved.</p>
</footer>

</body>
</html>
