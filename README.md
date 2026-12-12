# Ex.06 Design of a Standard Calculator
## Date:

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```html
<!DOCTYPE html>
<html>
<head>
    <title>Standard Calculator</title>

    <style>
        body {
            background-color: black;
            color: gold;
            text-align: center;
            font-family: Arial;
        }

        .calculator {
            background-color: #222;
            width: 300px;
            margin: auto;
            padding: 20px;
            border: 3px solid gold;
            border-radius: 15px;
        }

        input {
            width: 90%;
            height: 45px;
            font-size: 25px;
            text-align: right;
            margin-bottom: 15px;
        }

        button {
            width: 60px;
            height: 50px;
            margin: 4px;
            font-size: 20px;
            background-color: gold;
            color: black;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background-color: white;
        }
    </style>
</head>

<body>

    <h1>STANDARD CALCULATOR</h1>

    <div class="calculator">

        <input type="text" id="result" readonly>

        <br>

        <button onclick="clearDisplay()">C</button>
        <button onclick="display('%')">%</button>
        <button onclick="display('/')">/</button>
        <button onclick="display('*')">*</button>

        <br>

        <button onclick="display('7')">7</button>
        <button onclick="display('8')">8</button>
        <button onclick="display('9')">9</button>
        <button onclick="display('-')">-</button>

        <br>

        <button onclick="display('4')">4</button>
        <button onclick="display('5')">5</button>
        <button onclick="display('6')">6</button>
        <button onclick="display('+')">+</button>

        <br>

        <button onclick="display('1')">1</button>
        <button onclick="display('2')">2</button>
        <button onclick="display('3')">3</button>
        <button onclick="calculate()">=</button>

        <br>

        <button onclick="display('0')">0</button>
        <button onclick="display('.')">.</button>

    </div>

    <script>

        function display(value) {
            document.getElementById("result").value += value;
        }

        function clearDisplay() {
            document.getElementById("result").value = "";
        }

        function calculate() {
            try {
                let x = document.getElementById("result").value;

                document.getElementById("result").value = eval(x);

            }
            catch {
                document.getElementById("result").value = "Error";
            }
        }

    </script>

</body>
</html>
```

## OUTPUT:
<img width="1887" height="797" alt="Screenshot 2026-12-12 201817" src="https://github.com/user-attachments/assets/2e60732f-d5c9-4e00-99a1-b2b6072010a5" />


## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
