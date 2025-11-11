<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CS 1130 - Introduction to Computing Assignments</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            margin: 0;
            padding: 0;
        }

        header {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 20px;
        }

        .container {
            width: 80%;
            margin: auto;
            padding: 20px;
        }

        section {
            background-color: white;
            margin-bottom: 20px;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }

        h2 {
            color: #333;
        }

        .input-group {
            margin-bottom: 10px;
        }

        input[type="number"], input[type="button"] {
            padding: 8px;
            font-size: 16px;
        }

        .output {
            font-size: 18px;
            color: green;
        }

        footer {
            text-align: center;
            padding: 10px;
            background-color: #333;
            color: white;
        }
    </style>
</head>

<body>

    <header>
        <h1>CS 1130 - Introduction to Computing</h1>
        <p>by King Rommel S. Llego</p>
        <p>Ateneo de Davao University.</p>
    </header>

    <div class="container">
        <section id="assignment1">
            <h2>Conversion</h2>
            <h3>Celsius to Fahrenheit & Fahrenheit to Celsius</h3>
            <div class="input-group">
                <label for="celsius">Enter Celsius: </label>
                <input type="number" id="celsius" placeholder="Celsius">
                <input type="button" value="Convert to Fahrenheit" onclick="convertCelsiusToFahrenheit()">
                <p class="output" id="celsiusResult"></p>
            </div>
            <div class="input-group">
                <label for="fahrenheit">Enter Fahrenheit: </label>
                <input type="number" id="fahrenheit" placeholder="Fahrenheit">
                <input type="button" value="Convert to Celsius" onclick="convertFahrenheitToCelsius()">
                <p class="output" id="fahrenheitResult"></p>
            </div>
            <h3>Meters to Feet & Feet to Meters</h3>
            <div class="input-group">
                <label for="meters">Enter Meters: </label>
                <input type="number" id="meters" placeholder="Meters">
                <input type="button" value="Convert to Feet" onclick="convertMetersToFeet()">
                <p class="output" id="metersResult"></p>
            </div>
            <div class="input-group">
                <label for="feet">Enter Feet: </label>
                <input type="number" id="feet" placeholder="Feet">
                <input type="button" value="Convert to Meters" onclick="convertFeetToMeters()">
                <p class="output" id="feetResult"></p>
            </div>
        </section>

        <section id="assignment2">
            <h2>Income Tax Calculator</h2>
            <div class="input-group">
                <label for="income">Enter Income: </label>
                <input type="number" id="income" placeholder="Income">
                <input type="button" value="Calculate Tax" onclick="calculateIncomeTax()">
                <p class="output" id="taxResult"></p>
            </div>
        </section>

        <section id="assignment3">
            <h2>Factorial, Sum, and Average of First N Natural Numbers</h2>
            <div class="input-group">
                <label for="nValue">Enter N: </label>
                <input type="number" id="nValue" placeholder="Enter a number N">
                <input type="button" value="Calculate Factorial" onclick="calculateFactorial()">
                <p class="output" id="factorialResult"></p>
                <input type="button" value="Calculate Sum" onclick="calculateSum()">
                <p class="output" id="sumResult"></p>
                <input type="button" value="Calculate Average" onclick="calculateAverage()">
                <p class="output" id="averageResult"></p>
            </div>
        </section>

        <section id="assignment4">
            <h2>Simple Payroll</h2>
            <div class="input-group">
                <label for="hoursWorked">Enter Hours Worked: </label>
                <input type="number" id="hoursWorked" placeholder="Hours Worked">
            </div>
            <div class="input-group">
                <label for="hourlyRate">Enter Hourly Rate: </label>
                <input type="number" id="hourlyRate" placeholder="Hourly Rate">
            </div>
            <input type="button" value="Calculate Payroll" onclick="calculatePayroll()">
            <p class="output" id="payrollResult"></p>
        </section>
    </div>

    <footer>
        <p>&copy; 2025 CS 1130 - Introduction to Computing | Ateneo de Davao University</p>
    </footer>

    <script>
        // Assignment #1 Conversions
        function convertCelsiusToFahrenheit() {
            const celsius = parseFloat(document.getElementById('celsius').value);
            const fahrenheit = (celsius * 9/5) + 32;
            document.getElementById('celsiusResult').innerText = ${celsius}°C = ${fahrenheit.toFixed(2)}°F;
        }

        function convertFahrenheitToCelsius() {
            const fahrenheit = parseFloat(document.getElementById('fahrenheit').value);
            const celsius = (fahrenheit - 32) * 5/9;
            document.getElementById('fahrenheitResult').innerText = ${fahrenheit}°F = ${celsius.toFixed(2)}°C;
        }

        function convertMetersToFeet() {
            const meters = parseFloat(document.getElementById('meters').value);
            const feet = meters * 3.28084;
            document.getElementById('metersResult').innerText = ${meters} meters = ${feet.toFixed(2)} feet;
        }

        function convertFeetToMeters() {
            const feet = parseFloat(document.getElementById('feet').value);
            const meters = feet / 3.28084;
            document.getElementById('feetResult').innerText = ${feet} feet = ${meters.toFixed(2)} meters;
        }

        // Assignment #2 Income Tax Calculator
        function calculateIncomeTax() {
            const income = parseFloat(document.getElementById('income').value);
            let tax = 0;
            if (income <= 25000) {
                tax = income * 0.05;
            } else if (income <= 50000) {
                tax = income * 0.1;
            } else {
                tax = income * 0.15;
            }
            document.getElementById('taxResult').innerText = Tax: PHP ${tax.toFixed(2)};
        }

        // Assignment #3 Factorial, Sum, and Average of First N Natural Numbers
        function calculateFactorial() {
            const n = parseInt(document.getElementById('nValue').value);
            let factorial = 1;
            let i = 1;
            while (i <= n) {
                factorial *= i;
                i++;
            }
            document.getElementById('factorialResult').innerText = Factorial of ${n} is ${factorial};
        }

        function calculateSum() {
            const n = parseInt(document.getElementById('nValue').value);
            let sum = 0;
            let i = 1;
            do {
                sum += i;
                i++;
            } while (i <= n);
            document.getElementById('sumResult').innerText = Sum of first ${n} numbers is ${sum};
        }

        function calculateAverage() {
            const n = parseInt(document.getElementById('nValue').value);
            let sum = 0;
            for (let i = 1; i <= n; i++) {
                sum += i;
            }
            const average = sum / n;
            document.getElementById('averageResult').innerText = Average of first ${n} numbers is ${average.toFixed(2)};
        }

        // Assignment #4 Simple Payroll
        function calculatePayroll() {
            const hours = parseFloat(document.getElementById('hoursWorked').value);
            const rate = parseFloat(document.getElementById('hourlyRate').value);
            const payroll = hours * rate;
            document.getElementById('payrollResult').innerText = Payroll: PHP ${payroll.toFixed(2)};
        }
    </script>

</body>

</html>
