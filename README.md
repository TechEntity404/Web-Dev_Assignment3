# Web-Dev_Assignment3
Third KR Assignment

#### Student Profile Page & Result Calculator

A personal student profile webpage styled with an external CSS stylesheet alongside a JavaScript result calculator. This project fulfills two core web development tasks: building a structured profile page (profile.html + style.css) and performing automated grade, scholarship, and loop calculations (script.js). 

#### Project Structure

├── profile.html   # Main HTML page displaying student bio, lists, and timetable
├── style.css      # External stylesheet with forest green & warm sand theme
├── script.js      # JavaScript program for result calculation and even number sum
└── README.md      # Project documentation


#### Features

#### 1. Student Profile Page (profile.html & style.css)

* **Profile Header:** Displays the student's name (**Anshul Jain**), short introduction, circular framed profile photo with alt text, and a button link to the KRMU University website opening in a new tab (target="_blank").
* **Hobbies & Top Subjects:** Side-by-side cards featuring an unordered list (<ul>) of hobbies and an ordered list (<ol>) of top three subjects.
* **Weekly Timetable:** A styled HTML table with a <caption>, column headers (Day, Subject, Time), and class schedule rows.
* **External Styling:** Uses a warm ivory and deep forest green palette with clean spacing, borders, and alignment.

#### 2. Result Calculator (script.js)

* **Marks & Percentage:** Declares variables for student name and three subject marks (out of 100), then computes total marks and percentage using arithmetic operators.
* **Grade Evaluation:** Uses if / else if / else statements to assign grades (A for 75+, B for 60–74, C for 40–59, and Fail below 40).
* **Scholarship Check:** Uses comparison (>) and logical (&&) operators to verify if the percentage is above 80 and every subject score is above 60.
* **Even Numbers Loop:** Uses a for loop and the modulus (%) operator to print all even numbers from 1 to 20 and calculate their total sum.

#### How to Run in VS Code

1. Place profile.html, style.css, and script.js inside the same project folder in **VS Code**.
2. Right-click profile.html and select **Open with Live Server** (or double-click profile.html in your file explorer to open it in a browser).
3. To view the JavaScript output from script.js, right-click anywhere on the webpage, click **Inspect**, and open the **Console** tab (or press F12).