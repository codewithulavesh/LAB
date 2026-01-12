<!-- 1 LAB ! -->
<!-- 1 LAB ! -->
<!-- 1 LAB ! -->
<!-- 1 LAB ! -->
<!-- 1 LAB ! -->
<!-- 1 LAB ! -->
<!-- 1 LAB ! -->
<!-- 1 LAB ! -->
<!DOCTYPE html>

<head>
    <title>My First Web Page | vtucode</title>
</head>

<body>
    <!-- Moving text -->
    <marquee>Welcome to vtucode</marquee>

    <!-- Different heading tags -->
    <h1>This is an H1 heading</h1>
    <h2>This is an H2 heading</h2>
    <h3>This is an H3 heading</h3>
    <h4>This is an H4 heading</h4>
    <h5>This is an H5 heading</h5>
    <h6>This is an H6 heading</h6>

    <!-- Paragraph -->
    <p>This is a paragraph demonstrating the use of the paragraph tag in HTML.</p>

    <!-- Horizontal line -->
    <hr>

    <!-- Line break -->
    <p>This is a line of text before the break.<br>This is a line of text after the break.</p>

    <!-- Block Quote -->
    <blockquote>
        This is a blockquote. It is used to display a quotation or excerpt from another source.
    </blockquote>

    <!-- Pre tag -->
    <pre>
This is preformatted text.
It preserves spaces and line breaks.
    </pre>

    <!-- Different Logical Style tags -->
    <p>This is <b>bold</b> text.</p>
    <p>This is <i>italicized</i> text.</p>
    <p>This is <u>underlined</u> text.</p>
    <p>This is <sup>superscript</sup> text.</p>
    <p>This is <sub>subscript</sub> text.</p>
    <p>This is <em>emphasized</em> text.</p>
    <p>This is <strong>strong</strong> text.</p>
    <p>This is <mark>highlighted</mark> text.</p>
    <p>This is <small>small</small> text.</p>
    <p>This is <del>deleted</del> text.</p>
    <p>This is <ins>inserted</ins> text.</p>
    <p>This is <code>inline code</code> text.</p>
</body>

</html>
 
<!-- Lab 2  -->
<!-- Lab 2  -->
<!-- Lab 2  -->
<!-- Lab 2  -->
<!-- Lab 2  -->
<!-- Lab 2  -->
<!-- Lab 2  -->
<!-- Lab 2  -->
<!-- Lab 2  -->
<!DOCTYPE html>

<head>

    <title>Time Table | vtucode</title>
    
    <style>
        body {
            font-family: Arial, sans-serif;
        }

        table {
            width: 80%;
            margin: 20px auto;
            border-collapse: collapse;
        }

        th,
        td {
            border: 1px solid #ddd;
            padding: 8px;
            text-align: center;
        }

        th {
            background-color: #f4f4f4;
            color: #333;
        }

        tr:nth-child(even) {
            background-color: #f9f9f9;
        }

        tr:nth-child(odd) {
            background-color: #e6f7ff;
        }

        .lab-hour {
            background-color: #ffcccc;
        }

        .elective-hour {
            background-color: #ccffcc;
        }

        .highlight {
            font-weight: bold;
            color: #d63384;
        }

        tfoot {
            background-color: #e0e0e0;
            font-weight: bold;
        }
    </style>
</head>

<body>

    <h1 style="text-align: center;">Time Table</h1>

    <table>
        <thead>
            <tr>
                <th>Day/Time</th>
                <th>9:00 - 10:00</th>
                <th>10:00 - 11:00</th>
                <th>11:00 - 12:00</th>
                <th>12:00 - 1:00</th>
                <th>Lunch Break</th>
                <th>2:00 - 3:00</th>
                <th>3:00 - 4:00</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Monday</td>
                <td>Math</td>
                <td>English</td>
                <td class="lab-hour">Physics Lab</td>
                <td>Elective</td>
                <td rowspan="5" class="highlight">Break</td>
                <td class="elective-hour">Elective</td>
                <td>History</td>
            </tr>
            <tr>
                <td>Tuesday</td>
                <td class="elective-hour">Elective</td>
                <td>Biology</td>
                <td>Math</td>
                <td class="lab-hour">Chemistry Lab</td>
                <td>Geography</td>
                <td>PE</td>
            </tr>
            <tr>
                <td>Wednesday</td>
                <td>History</td>
                <td class="lab-hour">Computer Lab</td>
                <td>English</td>
                <td>Math</td>
                <td>Physics</td>
                <td class="elective-hour">Elective</td>
            </tr>
            <tr>
                <td>Thursday</td>
                <td>PE</td>
                <td>History</td>
                <td>Geography</td>
                <td class="elective-hour">Elective</td>
                <td>Biology</td>
                <td>Math</td>
            </tr>
            <tr>
                <td>Friday</td>
                <td class="lab-hour">Biology Lab</td>
                <td>Math</td>
                <td>English</td>
                <td>Physics</td>
                <td class="elective-hour">Elective</td>
                <td>Chemistry</td>
            </tr>
        </tbody>
        <tfoot>
            <tr>
                <td colspan="8">End of Timetable</td>
            </tr>
        </tfoot>
    </table>

</body>

</html>
 






















<!-- Lab 3  -->
<!-- Lab 3  -->
<!-- Lab 3  -->
<!-- Lab 3  -->
<!-- Lab 3  -->
<!-- Lab 3  -->
<!-- Lab 3  -->
<!DOCTYPE html>

<head>
    <title>Styled HTML Page | vtucode</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <h2>Main Heading</h2>
    <h3>Subheading</h3>
    <hr>
    <p>This is a paragraph demonstrating the basic text styling applied by CSS.</p>

    <div>
        This is a styled <strong>div</strong> element with padding and a light border. Inside the div, we can also use
        <span>span elements</span> that have their own styles, like this bold and orange text.
    </div>

    <p>Current time: <time>10:30 AM</time></p>

    <img src="https://vtucode.in/wp-content/uploads/2024/08/Web-Technology-Lab.jpg" alt="Placeholder Image">

    <p>Visit <a href="https://vtucode.in">vtucode.in</a> to learn more about our services.</p>

    <p class="highlight">This paragraph is highlighted with a yellow background.</p>
    <p class="center">This text is centered using a class selector.</p>

    <p id="special-paragraph">This is a special paragraph with unique styles applied through an ID selector.</p>

</body>

</html>
 
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

h2 {
    color: #2c3e50;
    font-size: 2em;
    margin-bottom: 10px;
}

h3 {
    color: #34495e;
    font-size: 1.5em;
    margin-bottom: 8px;
}

hr {
    border: 0;
    height: 2px;
    background-color: #e74c3c;
    margin: 20px 0;
}

p {
    font-family: 'Arial', sans-serif;
    line-height: 1.6;
    margin: 10px 0;
}

div {
    padding: 15px;
    border: 1px solid #bdc3c7;
    background-color: #ecf0f1;
}

span {
    color: #e67e22;
    font-weight: bold;
}

time::before {
    content: '⏰ ';
    color: #16a085;
}

img {
    margin-left: 15px;
    height: 300px;
    width: 400px;
    border-radius: 8px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
    max-width: 100%;
}

a {
    text-decoration: none;
    color: #ea0e4c;
}
a:hover {
    color: #6200ee;
    text-decoration: underline;
}

.highlight {
    background-color: yellow;
    padding: 3px;
}

.center {
    text-align: center;
}

#special-paragraph {
    font-size: 1.2em;
    color: #8e44ad;
    background-color: #f5f5f5;
    padding: 10px;
    border-left: 5px solid #8e44ad;
}

h2,
h3,
p {
    margin-left: 20px;
}
 
























<!-- Lab 4 -->
<!-- Lab 4 -->
<!-- Lab 4 -->
<!-- Lab 4 -->
<!-- Lab 4 -->
<!-- Lab 4 -->
<!-- Lab 4 -->
<!-- Lab 4 -->
<!-- Lab 4 -->
<!-- Lab 4 -->
<!-- Lab 4 -->
<!DOCTYPE html>

<head>
    <title>Registration Form | vtucode</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f4f8;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            width: 100%;
            max-width: 600px;
            background-color: #fff;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        h2 {
            text-align: center;
            color: #333;
            margin: 0;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 5px;
            margin-bottom: 10px;
        }

        label {
            font-size: 14px;
            color: #555;
        }

        input[type="text"],
        input[type="email"],
        input[type="password"],
        input[type="date"],
        select,
        textarea {
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-size: 14px;
        }

        .gender-options {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        input[type="submit"],
        input[type="reset"] {
            padding: 10px 20px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
            flex: 1;
        }

        .button-group {
            display: flex;
            gap: 10px;
            justify-content: center;
        }

        input[type="submit"] {
            background-color: #4CAF50;
            color: white;
        }

        input[type="reset"] {
            background-color: #f44336;
            color: white;
        }

        .form-group textarea {
            margin-bottom: 10px;
        }
    </style>
</head>

<body>
    <div class="container">
        <h2>Registration Form</h2>
        <form action="#" method="post">
            <div class="form-group">
                <label for="firstName">First Name:</label>
                <input type="text" id="firstName" name="firstName" required>
            </div>
            <div class="form-group">
                <label for="lastName">Last Name:</label>
                <input type="text" id="lastName" name="lastName" required>
            </div>
            <div class="form-group">
                <label for="email">Email:</label>
                <input type="email" id="email" name="email" required>
            </div>
            <div class="form-group">
                <label for="password">Password:</label>
                <input type="password" id="password" name="password" required>
            </div>
            <div class="form-group">
                <label for="dob">Date of Birth:</label>
                <input type="date" id="dob" name="dob">
            </div>
            <div class="form-group">
                <label>Gender:</label>
                <div class="gender-options">
                    <input type="radio" id="male" name="gender" value="male">
                    <label for="male">Male</label>
                    <input type="radio" id="female" name="gender" value="female">
                    <label for="female">Female</label>
                </div>
            </div>
            <div class="form-group">
                <label for="country">Country:</label>
                <select id="country" name="country">
                    <option value="usa">USA</option>
                    <option value="canada">Canada</option>
                    <option value="uk">UK</option>
                    <option value="india">India</option>
                </select>
            </div>
            <div class="form-group">
                <label for="bio">Bio:</label>
                <textarea id="bio" name="bio" rows="4"></textarea>
            </div>
            <div class="button-group">
                <input type="submit" value="Register">
                <input type="reset" value="Reset">
            </div>
        </form>
    </div>
</body>

</html>
 













<!-- Lab 5  -->
<!-- Lab 5  -->
<!-- Lab 5  -->
<!-- Lab 5  -->
<!-- Lab 5  -->
<!-- Lab 5  -->
<!-- Lab 5  -->
<!-- Lab 5  -->
<!-- Lab 5  -->
<!-- Lab 5  -->
<!-- Lab 5  -->
<!-- Lab 5  -->
<!-- Lab 5  -->
<!DOCTYPE html>
<html>
<head>
    <title>Newspaper | vtucode</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            padding: 15px;
            font-family: Arial, sans-serif;
            color: #000;
        }

        header {
            background: #7b38f7;
            color: #fff;
            padding: 15px 20px;
            border-radius: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        header a {
            font-size: 22px;
            font-weight: 600;
            color: #fff;
            text-decoration: none;
        }

        nav {
            display: flex;
            gap: 15px;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            text-decoration: underline;
        }

        .content {
            display: flex;
            gap: 20px;
            margin-bottom: 20px;
        }

        .main-content {
            flex: 1;
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 15px;
        }

        article {
            background: #fff;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            transition: all 0.3s;
        }

        article:hover {
            background: #e7ddfb;
            transform: translateY(-2px);
        }

        article h2 {
            color: #7b38f7;
            font-size: 1.2em;
            margin-bottom: 10px;
        }

        figure {
            background: #fafafa;
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 6px;
            text-align: center;
            margin: 10px 0;
        }

        img {
            max-width: 100%;
            height: auto;
            border-radius: 6px;
        }

        figcaption {
            font-size: 0.85em;
            color: #666;
            margin-top: 5px;
        }

        article p {
            line-height: 1.4;
            font-size: 0.95em;
        }

        aside {
            width: 280px;
            padding: 15px;
            background: #fff;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
            position: sticky;
            top: 15px;
            height: fit-content;
        }

        aside h3 {
            background: #000;
            color: #fff;
            padding: 8px;
            border-radius: 6px;
            text-align: center;
            margin-bottom: 12px;
        }

        aside ul {
            list-style: none;
            padding: 0;
        }

        aside li {
            margin-bottom: 10px;
        }

        aside a {
            color: #7b38f7;
            text-decoration: none;
            font-weight: bold;
        }

        aside a:hover {
            text-decoration: underline;
        }

        footer {
            background: #7b38f7;
            color: #fff;
            padding: 15px;
            text-align: center;
            border-radius: 8px;
        }

        @media (max-width: 768px) {
            header {
                flex-direction: column;
                gap: 10px;
            }

            .content {
                flex-direction: column;
            }

            aside {
                width: 100%;
                position: static;
            }

            .main-content {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <a href="#">Newspaper</a>
        <nav>
            <a href="#">Home</a>
            <a href="#">About</a>
            <a href="#">Contact</a>
        </nav>
    </header>

    <div class="content">
        <main class="main-content">
            <article>
                <h2>Article Title 1</h2>
                <figure>
                    <img src="https://via.placeholder.com/600x400" alt="News Image">
                    <figcaption>Image Caption</figcaption>
                </figure>
                <p>This is the content of the first article. Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
            </article>

            <article>
                <h2>Article Title 2</h2>
                <figure>
                    <img src="https://via.placeholder.com/600x400" alt="News Image">
                    <figcaption>Image Caption</figcaption>
                </figure>
                <p>This is the content of the second article. Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
            </article>

            <article>
                <h2>Article Title 3</h2>
                <figure>
                    <img src="https://via.placeholder.com/600x400" alt="News Image">
                    <figcaption>Image Caption</figcaption>
                </figure>
                <p>This is the content of the third article. Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
            </article>

            <article>
                <h2>Article Title 4</h2>
                <figure>
                    <img src="https://via.placeholder.com/600x400" alt="News Image">
                    <figcaption>Image Caption</figcaption>
                </figure>
                <p>This is the content of the fourth article. Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
            </article>
        </main>

        <aside>
            <h3>Related News</h3>
            <ul>
                <li><a href="#">Related News 1</a></li>
                <li><a href="#">Related News 2</a></li>
                <li><a href="#">Related News 3</a></li>
            </ul>
        </aside>
    </div>

    <footer>
        <p>© 2024 Newspaper. All rights reserved.</p>
    </footer>
</body>
</html>
 













<!-- Lab 6  -->
<!-- Lab 6  -->
<!-- Lab 6  -->
<!-- Lab 6  -->
<!-- Lab 6  -->
<!-- Lab 6  -->
<!-- Lab 6  -->
<!-- Lab 6  -->
<!-- Lab 6  -->
<!-- Lab 6  -->
<!-- Lab 6  -->
<!-- Lab 6  -->
<!-- Lab 6  -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Calculator</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: black;
            color: #ecf0f1;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        .calculator {
            background-color: #111;
            border: 1px solid white;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.5);
            width: 320px;
        }

        #result {
            width: 94%;
            height: 60px;
            font-size: 1.5em;
            padding: 10px;
            margin-bottom: 15px;
            border: none;
            border-radius: 10px;
            background-color: #7d7b7b;
            color: black;
            text-align: right;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        input[type="button"] {
            width: 100%;
            height: 60px;
            font-size: 1.2em;
            border: 1px solid gray;
            border-radius: 10px;
            background-color: #111;
            color: #ecf0f1;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        input[type="button"]:hover {
            background-color: #1e1d1d;
        }

        input[type="button"]:active {
            background-color: #1e1d1d;
        }

        .equal {
            background-color: #e74c3c;
        }

        .equal:hover {
            background-color: #c0392b;
        }

        .clear {
            background-color: #f39c12;
        }

        .clear:hover {
            background-color: #e67e22;
        }
    </style>
</head>
<body>

    <div class="calculator">
        <h1>Simple Calculator</h1>
        <input type="text" id="result" disabled>

        <div class="buttons">
            <input type="button" value="1" onclick="append('1')">
            <input type="button" value="2" onclick="append('2')">
            <input type="button" value="3" onclick="append('3')">
            <input type="button" value="+" onclick="append('+')">

            <input type="button" value="4" onclick="append('4')">
            <input type="button" value="5" onclick="append('5')">
            <input type="button" value="6" onclick="append('6')">
            <input type="button" value="-" onclick="append('-')">

            <input type="button" value="7" onclick="append('7')">
            <input type="button" value="8" onclick="append('8')">
            <input type="button" value="9" onclick="append('9')">
            <input type="button" value="*" onclick="append('*')">

            <input type="button" value="0" onclick="append('0')">
            <input type="button" value="C" class="clear" onclick="clearResult()">
            <input type="button" value="=" class="equal" onclick="calculate()">
            <input type="button" value="/" onclick="append('/')">
        </div>
    </div>

    <script>
        function append(value) {
            document.getElementById('result').value += value;
        }

        function clearResult() {
            document.getElementById('result').value = '';
        }

        function calculate() {
            try {
                let result = eval(document.getElementById('result').value);
                document.getElementById('result').value = result;
            } catch (error) {
                alert('Invalid Expression');
                clearResult();
            }
        }
    </script>

</body>
</html>
 













<!-- Lab 7  -->
<!-- Lab 7  -->
<!-- Lab 7  -->
<!-- Lab 7  -->
<!-- Lab 7  -->
<!-- Lab 7  -->
<!-- Lab 7  -->
<!-- Lab 7  -->
<!-- Lab 7  -->
<!-- Lab 7  -->


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JSON Utility</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f5f5f5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 600px;
            width: 100%;
            background: #2c2c2e;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.3);
        }
        h2 {
            color: #00bcd4;
            text-align: center;
            margin: 0 0 20px;
        }
        textarea, input {
            width: 100%;
            padding: 10px;
            margin: 8px 0;
            border: none;
            border-radius: 8px;
            background: #3a3a3c;
            color: #f0f0f0;
            font-size: 15px;
            box-sizing: border-box;
        }
        textarea {
            height: 80px;
            resize: vertical;
        }
        button {
            width: 100%;
            padding: 10px;
            margin: 6px 0;
            border: none;
            border-radius: 8px;
            color: #fff;
            font-size: 15px;
            cursor: pointer;
            transition: 0.3s;
        }
        .json-btn { background: #6217ef; }
        .json-btn:hover { background: #4a0fc7; }
        .csv-btn { background: #f39c12; }
        .csv-btn:hover { background: #e67e22; }
        .hash-btn { background: #e74c3c; }
        .hash-btn:hover { background: #c0392b; }
        .output {
            background: #fbfbfd;
            padding: 15px;
            border-radius: 8px;
            color: #333;
            margin-top: 15px;
            overflow-x: auto;
            display: none;
        }
        .output.show {
            display: block;
        }
        pre {
            margin: 0;
            white-space: pre-wrap;
            word-break: break-word;
        }
        .error { color: #e74c3c; }
    </style>
</head>
<body>
    <div class="container">
        <h2>JSON Utility</h2>
        
        <textarea id="jsonInput" placeholder='{"name": "John", "age": 30}'></textarea>
        <button class="json-btn" onclick="parseJSON()">Parse JSON</button>
        
        <textarea id="csvInput" placeholder="name,age\nJohn,30"></textarea>
        <button class="csv-btn" onclick="jsonToCSV()">JSON to CSV</button>
        <button class="csv-btn" onclick="csvToJSON()">CSV to JSON</button>
        
        <input id="hashInput" placeholder="Text to hash">
        <button class="hash-btn" onclick="generateHash()">Generate Hash</button>
        
        <div id="output" class="output"></div>
    </div>

    <script>
        const output = document.getElementById('output');

        function show(content, isError = false) {
            output.innerHTML = isError ? `<span class="error">${content}</span>` : content;
            output.classList.add('show');
        }

        function parseJSON() {
            const input = document.getElementById('jsonInput').value;
            try {
                const obj = JSON.parse(input);
                show(`<strong>Parsed:</strong><pre>${JSON.stringify(obj, null, 2)}</pre>`);
            } catch (e) {
                show('Error: Invalid JSON', true);
            }
        }

        function jsonToCSV() {
            const input = document.getElementById('csvInput').value;
            try {
                const arr = JSON.parse(input);
                const headers = Object.keys(arr[0]);
                const csv = [
                    headers.join(','),
                    ...arr.map(row => headers.map(h => row[h]).join(','))
                ].join('\n');
                show(`<strong>CSV:</strong><pre>${csv}</pre>`);
            } catch (e) {
                show('Error: Invalid JSON array', true);
            }
        }

        function csvToJSON() {
            const input = document.getElementById('csvInput').value;
            try {
                const [header, ...lines] = input.trim().split('\n');
                const headers = header.split(',');
                const json = lines.map(line => {
                    const values = line.split(',');
                    return headers.reduce((obj, h, i) => ({ ...obj, [h]: values[i] }), {});
                });
                show(`<strong>JSON:</strong><pre>${JSON.stringify(json, null, 2)}</pre>`);
            } catch (e) {
                show('Error: Invalid CSV', true);
            }
        }

        async function generateHash() {
            const text = document.getElementById('hashInput').value;
            if (!text) {
                show('Error: Enter text to hash', true);
                return;
            }
            const hash = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(text));
            const hex = Array.from(new Uint8Array(hash)).map(b => b.toString(16).padStart(2, '0')).join('');
            show(`<strong>SHA-256:</strong><pre>${hex}</pre>`);
        }
    </script>
</body>
</html>
 

















<!-- Lab 8  -->
<!-- Lab 8  -->
<!-- Lab 8  -->
<!-- Lab 8  -->
<!-- Lab 8  -->
<!-- Lab 8  -->
<!-- Lab 8  -->
<!-- Lab 8  -->
<!-- Lab 8  -->
<!-- Lab 8  -->
<!-- Lab 8  -->
<!-- FILE 1: visitor_counter.php -->
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Visitor Counter</title>
<style>
body {
    font-family: Arial, sans-serif;
    text-align: center;
    margin-top: 50px;
}
.counter {
    font-size: 24px;
    color: #333;
}
.heading {
    font-size: 28px;
    color: #007BFF;
}
</style>
</head>
<body>
<h1 class="heading">Welcome to <b style="color:red; font-size:35px;">V</b><b style="color:black;">tudeveloper!</b></h1>
<?php
// File to store visitor count
$file = "visitor_count.txt";

// Check if file exists, if not create and initialize with 0
if (!file_exists($file)) {
    file_put_contents($file, 0);
}

// Read current visitor count
$visitorCount = (int)file_get_contents($file);

// Increment visitor count
$visitorCount++;

// Update the file
file_put_contents($file, $visitorCount);

echo "<p class='counter'>Total Visitors: $visitorCount</p>";
?>
</body>
</html>

<!-- ======================================== -->
<!-- FILE 2: setup_database.sql -->
<!-- ======================================== -->

CREATE DATABASE student_db;
USE student_db;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    grade INT NOT NULL
);

INSERT INTO students (name, grade) VALUES
('Abhishek', 85),
('Basava', 92),
('Santosh', 78),
('Aaditya', 88),
('Dileep', 95);



<!-- ======================================== -->
<!-- FILE 3: student_sorting.php -->
<!-- ======================================== -->

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Student Records Sorting</title>
<style>
body {
    font-family: Arial, sans-serif;
    text-align: center;
    margin-top: 50px;
}
table {
    margin: 20px auto;
    border-collapse: collapse;
    width: 50%;
}
th, td {
    border: 1px solid #ccc;
    padding: 10px;
    text-align: center;
}
th {
    background-color: #f4f4f4;
}
</style>
</head>
<body>
<h1>Sorted Student Records</h1>
<?php
// Database connection
$conn = new mysqli('localhost', 'root', '', 'student_db');
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

// Fetch student records
$result = $conn->query("SELECT * FROM students");
$students = [];
while ($row = $result->fetch_assoc()) {
    $students[] = $row;
}

// Selection Sort Function
function selectionSort(&$arr) {
    $n = count($arr);
    for ($i = 0; $i < $n - 1; $i++) {
        $minIdx = $i;
        for ($j = $i + 1; $j < $n; $j++) {
            if ($arr[$j]['grade'] < $arr[$minIdx]['grade']) {
                $minIdx = $j;
            }
        }
        // Swap
        $temp = $arr[$minIdx];
        $arr[$minIdx] = $arr[$i];
        $arr[$i] = $temp;
    }
}

// Sort the records
selectionSort($students);

// Display sorted records
echo "<table>";
echo "<tr><th>ID</th><th>Name</th><th>Grade</th></tr>";
foreach ($students as $student) {
    echo "<tr><td>{$student['id']}</td><td>{$student['name']}</td><td>{$student['grade']}</td></tr>";
}
echo "</table>";

$conn->close();
?>
</body>
</html>

Lab 9
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>jQuery Script</title>
  <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
  <style>
    body {
      font-family: Arial, sans-serif;
    }
    .container {
      margin: 20px;
    }
    button {
      background-color: rgb(39, 212, 39);
      border: none;
      color: aliceblue;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      border-radius: 2px;
      padding-bottom: 5px;
    }
    p, ul {
      margin: 10px 0;
    }
    .animated-div {
      width: 100px;
      height: 100px;
      background-color: lightblue;
      margin-top: 20px;
    }
    .highlight {
      border: 2px solid rgb(5, 242, 96);
    }
  </style>
</head>
<body>
  <div class="container">
    <button id="appendContent">Append Content</button>
    <button id="animateElement">Animate Element</button>
    <p id="paragraph">This is a paragraph.</p>
    <ul id="list">
      <li>Item 1</li>
      <li>Item 2</li>
    </ul>
    <div class="animated-div"></div>
  </div>
  <script src="script.js"></script>
  <script>
    $(document).ready(function () {
      // a. Append content to paragraph and list
      $('#appendContent').click(function () {
        $('#paragraph').append(' Appended text.');
        $('#list').append('<li>Appended item</li>');
      });

      // b. Animate element
      $('#animateElement').click(function () {
        $('.animated-div').animate(
          {
            width: '200px',
            height: '200px',
          },
          1000,
          function () {
            // c. Change the color after animation
            $(this).css('background-color', 'blueviolet').addClass('highlight');
          }
        );
      });
    });
  </script>
</body>
</html>







<!-- Lab 10  -->
<!-- Lab 10  -->
<!-- Lab 10  -->
<!-- Lab 10  -->
<!-- Lab 10  -->
<!-- Lab 10  -->
<!-- Lab 10  -->
<!-- Lab 10  -->
<!-- Lab 10  -->
<!-- Lab 10  -->
<!-- Lab 10  -->
<!-- Lab 10  -->
<!-- Lab 10  -->



<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AJAX and JSON Examples</title>
  <style>
    body {
      font-family: Arial, sans-serif;
    }
    .container {
      margin: 20px;
    }
    button {
      margin: 10px 0;
      padding: 10px 15px;
      cursor: pointer;
      border: none;
      color: #f9f9f9;
      background-color: rgb(26, 190, 73);
    }
    #content, #jsonContent {
      margin-top: 20px;
      padding: 10px;
      border: 1px solid #ccc;
      background-color: #f9f9f9;
    }
  </style>
  <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
</head>
<body>
  <div class="container">
    <h1>AJAX and JSON Examples</h1>

    <!-- Buttons -->
    <button id="loadTextJS">Operation without jQuery</button>
    <button id="loadTextJQ">Operation with jQuery</button>
    <button id="loadJSON">getJSON</button>
    <button id="parseJSON">Parse JSON</button>

    <!-- Content -->
    <div id="content"></div>
    <div id="jsonContent"></div>
  </div>
  

<script>

// without jQuery ajax Method

document.getElementById("loadTextJS").addEventListener("click", function () {
  const xhr = new XMLHttpRequest();
  xhr.open("GET", "example.txt", true); // Assuming "example.txt" is in the same directory
  xhr.onload = function () {
    if (xhr.status === 200) {
      document.getElementById("content").innerText = xhr.responseText;
    }
  };
  xhr.onerror = function () {
    console.error("An error occurred while processing the request.");
  };
  xhr.send();
});

// with jQuery's ajax method

$("#loadTextJQ").click(function () {
  $.ajax({
    url: "example.txt", // Assuming "example.txt" is in the same directory
    method: "GET",
    success: function (data) {
      $("#content").text(data);
    },
    error: function () {
      console.error("Error loading the text file.");
    },
  });
});

// jQuery's getJSON method

$("#loadJSON").click(function () {
  $.getJSON("example.json", function (data) {
    let output = "JSON Data:";
    $.each(data, function (key, value) {
      output += `${key}: ${value}`;
    });
    output += "";
    $("#jsonContent").html(output);
  });
});

//  jQuery's parseJSON method

$("#parseJSON").click(function () {
  const jsonString = '{"name": "John Doe", "age": 30, "city": "New York"}';
  const jsonObj = $.parseJSON(jsonString);

  let output = "Parsed JSON:";
  for (let key in jsonObj) {
    output += `${key}: ${jsonObj[key]}`;
  }
  output += "";
  $("#jsonContent").html(output);
});

</script>

</body>
</html>



