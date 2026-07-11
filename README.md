<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Brew Haven Café</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <style>
        *{
            margin:0;
            padding:0;
            box-sizing:border-box;
            font-family:'Poppins',sans-serif;
            scroll-behavior:smooth;
        }

        body{
            background:#faf8f5;
            color:#333;
        }

        header{
            position:fixed;
            width:100%;
            top:0;
            background:#3e2723;
            color:white;
            padding:18px 8%;
            display:flex;
            justify-content:space-between;
            align-items:center;
            z-index:1000;
        }

        .logo{
            font-size:28px;
            font-weight:700;
            color:#ffcc80;
        }

        nav a{
            text-decoration:none;
            color:white;
            margin-left:30px;
            transition:.3s;
        }

        nav a:hover{
            color:#ffcc80;
        }

        .hero{
            height:100vh;
            background:
            linear-gradient(rgba(0,0,0,.5),rgba(0,0,0,.5)),
            url("https://images.unsplash.com/photo-1509042239860-f550ce710b93?auto=format&fit=crop&w=1400&q=80");
            background-size:cover;
            background-position:center;
            display:flex;
            align-items:center;
            justify-content:center;
            text-align:center;
            color:white;
            padding:20px;
        }

        .hero h1{
            font-size:60px;
            margin-bottom:20px;
        }

        .hero p{
            font-size:20px;
            margin-bottom:30px;
        }

        .btn{
            display:inline-block;
            background:#ff9800;
            color:white;
            padding:14px 30px;
            text-decoration:none;
            border-radius:30px;
            transition:.3s;
        }

        .btn:hover{
            background:#e68900;
        }

        section{
            padding:90px 8%;
        }

        .title{
            text-align:center;
            margin-bottom:50px;
        }

        .title h2{
            font-size:38px;
            color:#3e2723;
        }

        .menu{
            display:grid;
            grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
            gap:30px;
        }

        .card{
            background:white;
            border-radius:15px;
            overflow:hidden;
            box-shadow:0 10px 25px rgba(0,0,0,.1);
            transition:.3s;
        }

        .card:hover{
            transform:translateY(-10px);
        }

        .card img{
            width:100%;
            height:220px;
            object-fit:cover;
        }

        .card-content{
            padding:20px;
        }

        .card h3{
            margin-bottom:10px;
            color:#3e2723;
        }

        .price{
            color:#ff9800;
            font-size:20px;
            font-weight:bold;
            margin-top:10px;
        }

        .about{
            display:grid;
            grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
            gap:40px;
            align-items:center;
        }

        .about img{
            width:100%;
            border-radius:15px;
        }

        .testimonial{
            display:grid;
            grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
            gap:30px;
        }

        .review{
            background:white;
            padding:25px;
            border-left:5px solid #ff9800;
            box-shadow:0 10px 20px rgba(0,0,0,.08);
        }

        .contact{
            text-align:center;
            background:#3e2723;
            color:white;
            border-radius:15px;
        }

        .contact p{
            margin:12px 0;
        }

        footer{
            background:#2a1a17;
            color:white;
            text-align:center;
            padding:20px;
        }

        @media(max-width:768px){

            .hero h1{
                font-size:40px;
            }

            nav{
                display:none;
            }

        }

    </style>

</head>
<body>

<header>

<div class="logo">☕ Brew Haven</div>

<nav>
<a href="#">Home</a>
<a href="#menu">Menu</a>
<a href="#about">About</a>
<a href="#reviews">Reviews</a>
<a href="#contact">Contact</a>
</nav>

</header>

<section class="hero">

<div>

<h1>Fresh Coffee, Every Day</h1>

<p>Handcrafted coffee, homemade desserts, and a cozy place to relax.</p>

<a href="#menu" class="btn">View Menu</a>

</div>

</section>

<section id="menu">

<div class="title">
<h2>Our Popular Menu</h2>
</div>

<div class="menu">

<div class="card">
<img src="https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?auto=format&fit=crop&w=800&q=80">
<div class="card-content">
<h3>Cappuccino</h3>
<p>Rich espresso with creamy steamed milk.</p>
<div class="price">$4.50</div>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1511920170033-f8396924c348?auto=format&fit=crop&w=800&q=80">
<div class="card-content">
<h3>Latte</h3>
<p>Smooth espresso blended with silky milk.</p>
<div class="price">$5.00</div>
</div>
</div>

<div class="card">
<img src="https://images.unsplash.com/photo-1519864600265-abb23847ef2c?auto=format&fit=crop&w=800&q=80">
<div class="card-content">
<h3>Chocolate Cake</h3>
<p>Fresh baked with premium chocolate.</p>
<div class="price">$6.00</div>
</div>
</div>

</div>

</section>

<section id="about">

<div class="title">
<h2>About Us</h2>
</div>

<div class="about">

<img src="https://images.unsplash.com/photo-1554118811-1e0d58224f24?auto=format&fit=crop&w=900&q=80">

<div>

<h2>Welcome to Brew Haven</h2>

<br>

<p>
We believe every cup tells a story. From ethically sourced coffee beans to freshly baked pastries, our mission is to create unforgettable moments in a warm and welcoming atmosphere.
</p>

<br>

<a href="#" class="btn">Learn More</a>

</div>

</div>

</section>

<section id="reviews">

<div class="title">
<h2>Customer Reviews</h2>
</div>

<div class="testimonial">

<div class="review">
⭐⭐⭐⭐⭐
<p><br>"The best coffee in town! Cozy atmosphere and amazing staff."</p>
<br>
<strong>- Emma</strong>
</div>

<div class="review">
⭐⭐⭐⭐⭐
<p><br>"Absolutely love their cappuccino and chocolate cake."</p>
<br>
<strong>- James</strong>
</div>

<div class="review">
⭐⭐⭐⭐⭐
<p><br>"Perfect place for work, meetings, or relaxing with friends."</p>
<br>
<strong>- Sophia</strong>
</div>

</div>

</section>

<section id="contact">

<div class="contact">

<h2>Visit Us</h2>

<br>

<p>📍 123 Coffee Street, Your City</p>

<p>📞 +1 (555) 123-4567</p>

<p>✉ hello@brewhaven.com</p>

<br>

<a href="#" class="btn">Reserve a Table</a>

</div>

</section>

<footer>

<p>© 2026 Brew Haven Café | Made with ❤️</p>

</footer>

</body>
</html>
