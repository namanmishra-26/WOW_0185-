<!DOCTYPE html>
<html>
<head>
    <title>Responsive Product Grid</title>

    <style>
        body {
            font-family: Arial;
            background-color: lightgray;
            margin: 0;
            padding: 20px;
        }

        h1 {
            text-align: center;
            color: darkblue;
        }

        .container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
        }

        .product {
            background-color: white;
            padding: 20px;
            text-align: center;
            border: 1px solid gray;
            border-radius: 10px;
        }

        .product img {
            width: 100%;
            height: 150px;
        }

        .product h2 {
            color: darkblue;
        }

        .product p {
            color: green;
        }

        button {
            background-color: blue;
            color: white;
            padding: 10px 20px;
            border: none;
            cursor: pointer;
        }

        /* Tablet View */
        @media (max-width: 768px) {
            .container {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        /* Mobile View */
        @media (max-width: 480px) {
            .container {
                grid-template-columns: 1fr;
            }
        }

    </style>
</head>

<body>

    <h1>Our Products</h1>

    <div class="container">

        <div class="product">
            <img src="https://via.placeholder.com/200" alt="Laptop">
            <h2>Laptop</h2>
            <p>Price: ₹45,000</p>
            <button>Buy Now</button>
        </div>

        <div class="product">
            <img src="https://via.placeholder.com/200" alt="Mobile">
            <h2>Mobile</h2>
            <p>Price: ₹15,000</p>
            <button>Buy Now</button>
        </div>

        <div class="product">
            <img src="https://via.placeholder.com/200" alt="Headphones">
            <h2>Headphones</h2>
            <p>Price: ₹2,000</p>
            <button>Buy Now</button>
        </div>

        <div class="product">
            <img src="https://via.placeholder.com/200" alt="Smart Watch">
            <h2>Smart Watch</h2>
            <p>Price: ₹3,000</p>
            <button>Buy Now</button>
        </div>

        <div class="product">
            <img src="https://via.placeholder.com/200" alt="Camera">
            <h2>Camera</h2>
            <p>Price: ₹25,000</p>
            <button>Buy Now</button>
        </div>

        <div class="product">
            <img src="https://via.placeholder.com/200" alt="Speaker">
            <h2>Speaker</h2>
            <p>Price: ₹1,500</p>
            <button>Buy Now</button>
        </div>

    </div>

</body>
</html>