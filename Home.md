Welcome to the Login Page wiki!<br>
🔐 Login Page – Project Wiki<br>
Welcome to the Login Page Wiki! This page offers detailed technical documentation, design decisions, and usage instructions for the Login Page project.

## 🔗 Live Demo Click Below Link For Live Preview.

👉 [Click here to view the live project](https://SachinOjha2001.github.io/LoginPage/)
<br>

<br>[br=New Line]<br>

📋 Table of Contents
[Overview]

[Features]

[Technologies Used]

[File Structure]
[Code Breakdown]
[HTML]

[CSS]
[JavaScript]
[Validation Logic]

[Responsiveness]

[Future Improvements]
[Screenshots]
[Author]

🧾 Overview
This is a simple yet functional Login Page built using HTML, CSS, and JavaScript. It is designed to demonstrate form input handling, validation, and responsive design principles for beginners.

✅ Features
Clean and modern UI

Field validation for empty inputs

Dynamic success and error messages

Reset button functionality

Mobile responsive layout

Hover effects on buttons

🛠 Technologies Used
HTML5 – Markup structure

CSS3 – Styling and layout

Vanilla JavaScript – Form logic and validation

🗂 File Structure
Login-Page-Project/<br>

├── index.html       # Main HTML file<br>
├── index.css        # Styling for the login page<br>
└── (Optional) README.md<br><br>

🧩 Code Breakdown<br>
📄 HTML<br>
The page includes:<br>

A form inside a div.login-container

Inputs for username and password

Buttons for Login and Reset

A p tag for status messages
<br><br>

🎨 CSS
Styling includes:

Centered layout using Flexbox

Rounded inputs and buttons

Hover effects

Responsive rules for small screens
<br><br>

⚙ JavaScript
Basic validation logic:

Checks if both fields are filled

Displays success or error message dynamically

resetForm() resets both fields and messages
<br><br>

🛡 Validation Logic

if (username === "" || password === "") {<br>
    message.style.color = "red";<br>
    message.innerText = "Please fill in all fields!";<br>
} else {<br>
    message.style.color = "green";<br>
    message.innerText = "Login successful!";<br>
}
This logic ensures the form is not submitted unless both inputs are filled.<br>

📱 Responsiveness<br>
@media (max-width: 400px) {<br>
    .login-container {<br>
        width: 90%;<br>
    }
}
The design adjusts to smaller screen widths, improving mobile usability.<br>
<br><br>

🚀 Future Improvements
Connect to backend authentication (e.g., Node.js, PHP)

Include password visibility toggle

Add "Remember me" functionality

Store user input using localStorage/sessionStorage

Add input validation (e.g., regex for email)
<br><br>

🖼 Screenshots

![image](https://github.com/user-attachments/assets/bcc22c48-8e90-45fe-94bc-ea221ec12198)

![image](https://github.com/user-attachments/assets/077837d9-7512-4309-b604-6e8d30191d71)

![image](https://github.com/user-attachments/assets/561faf82-abf4-411c-8c87-3c4a2e136ef5)
<br><br>

👤 Author
Sachin Kumar Ojha <br>
Student | Developer | Explorer

