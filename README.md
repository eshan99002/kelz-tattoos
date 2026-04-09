<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>KELZ Tattoos</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #0d0d0d;
            color: white;
        }

        header {
            background: black;
            padding: 20px;
            text-align: center;
            font-size: 30px;
            font-weight: bold;
            letter-spacing: 4px;
        }

        nav {
            text-align: center;
            background: #111;
            padding: 10px;
        }

        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
        }

        nav a:hover {
            color: red;
        }

        .hero {
            text-align: center;
            padding: 100px 20px;
            background: black;
        }

        .hero h1 {
            font-size: 50px;
        }

        .section {
            padding: 40px;
            text-align: center;
        }

        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            padding: 20px;
        }

        .gallery img {
            width: 100%;
            border-radius: 10px;
            transition: 0.3s;
            background: white;
        }

        .gallery img:hover {
            transform: scale(1.05);
        }

        .btn {
            display: inline-block;
            padding: 12px 25px;
            background: red;
            color: white;
            text-decoration: none;
            border-radius: 5px;
            margin-top: 10px;
        }

        .btn:hover {
            background: darkred;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: black;
            margin-top: 20px;
        }
    </style>
</head>

<body>

<header>
    KELZ TATTOOS
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Gallery</a>
    <a href="#">Contact</a>
</nav>

<div class="hero">
    <h1>Custom Tattoo Designs</h1>
    <p>Real Work • Custom Art • Street Style</p>
</div>


<div class="section">
    <h2>Book Now</h2>
    <p>Click below to contact me on Instagram</p>

    <a href="https://www.instagram.com/kelz_yng" target="_blank" class="btn">
        📩 Contact Me on Instagram
    </a>
</div>

<footer>
    © 2026 KELZ Tattoos | IG: kelz_yng
</footer>

</body>
</html>
