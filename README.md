# User Registration Form

## 📌 Overview
This project is a simple **User Registration Form** built with **HTML5**.  
It demonstrates how to collect user details such as **name, email, password, gender, and country**.  
The form uses different **HTML input types** to ensure correct data entry.

---

## 🚀 Features
- Collects **Full Name**, **Email**, and **Password**
- Includes **Radio Buttons** for gender selection
- Includes a **Dropdown Menu** for selecting a country
- Uses **Form validation** (`required`, `type`, and `minlength` attributes)
- Submits data using the **POST method**

---

## 🛠️ Technologies Used

## 💻 Code Example
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>User Registration Form</title>
</head>
<body>
  <h2>User Registration</h2>
  <form action="#" method="post">
    <label for="fullname">Full Name:</label>
    <input type="text" id="fullname" name="fullname" required>
    <br><br>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>
    <br><br>

    <label for="password">Password:</label>
    <input type="password" id="password" name="password" minlength="6" required>
    <br><br>

    <label>Gender:</label>
    <input type="radio" name="gender" value="male" required> Male
    <input type="radio" name="gender" value="female"> Female
    <br><br>

    <label for="country">Country:</label>
    <select id="country" name="country" required>
      <option value="">--Select--</option>
      <option value="Kenya">Kenya</option>
      <option value="Uganda">Uganda</option>
      <option value="Tanzania">Tanzania</option>
      <option value="Nigeria">Nigeria</option>
    </select>
    <br><br>

    <button type="submit">Register</button>
  </form>
</body>
</html>

