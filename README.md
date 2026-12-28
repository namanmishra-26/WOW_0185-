
<!DOCTYPE html>
<html>
<head>
    <title>E-commerce Navbar</title>

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial;
            background-color: lightgray;
        }

        /* Navbar */
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: navy;
            padding: 15px 30px;
            color: white;
        }

        /* Logo */
        .logo {
            font-size: 25px;
            font-weight: bold;
        }

        /* Navigation Links */
        .nav-links {
            display: flex;
            gap: 25px;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            font-size: 17px;
        }

        .nav-links a:hover {
            color: yellow;
        }

        /* Search Box */
        .search input {
            padding: 8px;
            border: none;
            border-radius: 5px;
        }

        .search button {
            padding: 8px 12px;
            background-color: orange;
            border: none;
            border-radius: 5px;
        }

        /* Mobile View */
        @media (max-width: 600px) {

            .navbar {
                flex-direction: column;
                gap: 15px;
            }

            .nav-links {
                flex-direction: column;
                text-align: center;
                gap: 12px;
            }

            .search input {
                width: 150px;
            }
        }

    </style>
</head>

<body>

    <nav class="navbar">

        <div class="logo">MyShop</div>

        <div class="nav-links">
            <a href="#">Home</a>
            <a href="#">Products</a>
            <a href="#">About</a>
            <a href="#">Contact</a>
            <a href="#">Cart</a>
        </div>

        <div class="search">
            <input type="text" placeholder="Search products">
            <button>Search</button>
        </div>

    </nav>

    <h1 style="text-align:center; margin-top:50px;">
        Welcome to MyShop
    </h1>

    <p style="text-align:center; margin-top:15px;">
        Your Online Shopping Destination
    </p>

</body>
</html>
