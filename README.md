<!DOCTYPE html>
<html>
<head>
    <title>Navigation Menu</title>

    <style>
        body {
            font-family: Arial;
            margin: 0;
            background-color: lightgray;
        }

        h1 {
            text-align: center;
            color: darkblue;
        }

        /* Block Element */
        .header {
            background-color: navy;
            color: white;
            padding: 15px;
            text-align: center;
            display: block;
        }

        /* Navigation Menu */
        .navbar {
            background-color: black;
            padding: 15px;
        }

        /* Inline Element */
        .navbar a {
            color: white;
            text-decoration: none;
            margin: 15px;
            display: inline;
        }

        /* Inline-block Element */
        .box {
            display: inline-block;
            background-color: skyblue;
            padding: 20px;
            margin: 10px;
            width: 120px;
            text-align: center;
        }

        /* Float Property */
        .left {
            float: left;
        }

        .right {
            float: right;
        }

        /* Clear Property */
        .clear {
            clear: both;
        }

    </style>
</head>

<body>

    <div class="header">
        <h1>My Website</h1>
    </div>

    <div class="navbar">
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Services</a>
        <a href="#">Contact</a>
    </div>

    <h1>Welcome to My Website</h1>

    <div class="box left">
        Left Box
    </div>

    <div class="box right">
        Right Box
    </div>

    <div class="clear"></div>

    <h2 style="text-align:center;">Thank You for Visiting!</h2>

</body>
</html>