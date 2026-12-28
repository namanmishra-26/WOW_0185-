# WOW_0185-
<!DOCTYPE html>
<html>
<head>
    <title>Student Registration Form</title>
</head>
<body>

    <h1>Student Registration Form</h1>

    <form action="#" method="post">

        <label>Full Name:</label>
        <input type="text" name="name"
        placeholder="Enter your full name" required>
        <br><br>

        <label>Email Address:</label>
        <input type="email" name="email"
        placeholder="Enter your email" required>
        <br><br>

        <label>Password:</label>
        <input type="password" name="password"
        placeholder="Enter your password" required>
        <br><br>

        <label>Mobile Number:</label>
        <input type="tel" name="mobile"
        placeholder="Enter mobile number" required>
        <br><br>

        <label>Date of Birth:</label>
        <input type="date" name="dob" required>
        <br><br>

        <label>Gender:</label>
        <input type="radio" name="gender" value="Male" required> Male
        <input type="radio" name="gender" value="Female"> Female
        <br><br>

        <label>Course:</label>
        <select name="course" required>
            <option value="">Select Course</option>
            <option>B.Tech</option>
            <option>BCA</option>
            <option>BBA</option>
            <option>MCA</option>
        </select>
        <br><br>

        <label>Address:</label>
        <br>
        <textarea name="address" rows="4" cols="30"
        placeholder="Enter your address"></textarea>
        <br><br>

        <button type="submit">Register</button>
        <button type="reset">Reset</button>

    </form>

</body>
</html>