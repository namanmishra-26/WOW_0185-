 
    <!DOCTYPE html>
<html>
<head>
    <title>Student Profile Card</title>

    <style>
        body {
            background-color: lightblue;
            font-family: Arial;
            margin: 0;
            height: 100vh;

            display: flex;
            justify-content: center;
            align-items: center;
        }

        .card {
            background-color: white;
            width: 300px;
            padding: 25px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 0 10px gray;

            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        img {
            width: 100px;
            height: 100px;
            border-radius: 50%;
        }

        h2 {
            color: darkblue;
        }

        p {
            color: gray;
            font-size: 16px;
        }

        button {
            background-color: blue;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
        }

    </style>
</head>

<body>

    <div class="card">

        <img src="https://via.placeholder.com/100"
        alt="Student Profile">

        <h2>Rahul Sharma</h2>

        <p>Student of B.Tech CSE</p>

        <p>Roll No: 101</p>

        <p>Email: rahul@gmail.com</p>

        <button>View Profile</button>

    </div>

</body>
</html>