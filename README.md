# Ex.No:06 JavaScript Calculator
## Name:YUVARAJ C
## Ref no.:26012582
## Date:07/12/2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JavaScript Calculator</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      background-color: #121212;
    }

    .calculator {
      background-color: #1e1e1e;
      padding: 20px;
      border-radius: 16px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
      width: 320px;
    }

    .display {
      width: 100%;
      height: 80px;
      background-color: #2b2b2b;
      color: #ffffff;
      border: none;
      border-radius: 10px;
      margin-bottom: 16px;
      padding: 15px;
      text-align: right;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      overflow: hidden;
    }

    .previous-operand {
      color: #a0a0a0;
      font-size: 0.9rem;
      min-height: 1.2rem;
    }

    .current-operand {
      font-size: 2rem;
      font-weight: bold;
      word-wrap: break-word;
      word-break: break-all;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }

    button {
      height: 55px;
      font-size: 1.25rem;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      background-color: #333333;
      color: #ffffff;
      transition: background-color 0.15s, transform 0.05s;
    }

    button:hover {
      background-color: #444444;
    }

    button:active {
      transform: scale(0.96);
    }

    .operator {
      background-color: #ff9f0a;
      color: #ffffff;
      font-weight: bold;
    }

    .operator:hover {
      background-color: #ffb340;
    }

    .action {
      background-color: #505050;
      color: #ffffff;
    }

    .action:hover {
      background-color: #666666;
    }

    .span-two {
      grid-column: span 2;
    }
  </style>
</head>
<body>

  <div class="calculator">
    <div class="display">
      <div class="previous-operand" id="previous-operand"></div>
      <div class="current-operand" id="current-operand">0</div>
    </div>
    <div class="buttons">
      <button class="action span-two" onclick="clearAll()">AC</button>
      <button class="action" onclick="deleteNumber()">DEL</button>
      <button class="operator" onclick="chooseOperation('÷')">÷</button>

      <button onclick="appendNumber('7')">7</button>
      <button onclick="appendNumber('8')">8</button>
      <button onclick="appendNumber('9')">9</button>
      <button class="operator" onclick="chooseOperation('×')">×</button>

      <button onclick="appendNumber('4')">4</button>
      <button onclick="appendNumber('5')">5</button>
      <button onclick="appendNumber('6')">6</button>
      <button class="operator" onclick="chooseOperation('-')">−</button>

      <button onclick="appendNumber('1')">1</button>
      <button onclick="appendNumber('2')">2</button>
      <button onclick="appendNumber('3')">3</button>
      <button class="operator" onclick="chooseOperation('+')">+</button>

      <button onclick="appendNumber('0')" class="span-two">0</button>
      <button onclick="appendNumber('.')">.</button>
      <button class="operator" onclick="compute()">=</button>
    </div>
  </div>

  <script>
    let currentOperand = '0';
    let previousOperand = '';
    let operation = undefined;

    const currentOperandElement = document.getElementById('current-operand');
    const previousOperandElement = document.getElementById('previous-operand');

    function updateDisplay() {
      currentOperandElement.innerText = currentOperand;
      if (operation != null) {
        previousOperandElement.innerText = `${previousOperand} ${operation}`;
      } else {
        previousOperandElement.innerText = '';
      }
    }

    function appendNumber(number) {
      if (number === '.' && currentOperand.includes('.')) return;
      if (currentOperand === '0' && number !== '.') {
        currentOperand = number;
      } else {
        currentOperand = currentOperand.toString() + number.toString();
      }
      updateDisplay();
    }

    function chooseOperation(op) {
      if (currentOperand === '') return;
      if (previousOperand !== '') {
        compute();
      }
      operation = op;
      previousOperand = currentOperand;
      currentOperand = '';
      updateDisplay();
    }

    function compute() {
      let computation;
      const prev = parseFloat(previousOperand);
      const current = parseFloat(currentOperand);
      if (isNaN(prev) || isNaN(current)) return;

      switch (operation) {
        case '+':
          computation = prev + current;
          break;
        case '-':
          computation = prev - current;
          break;
        case '×':
          computation = prev * current;
          break;
        case '÷':
          if (current === 0) {
            alert("Cannot divide by zero");
            clearAll();
            return;
          }
          computation = prev / current;
          break;
        default:
          return;
      }

      // Fix floating-point precision issues (e.g., 0.1 + 0.2)
      currentOperand = Math.round(computation * 1000000000) / 1000000000;
      operation = undefined;
      previousOperand = '';
      updateDisplay();
    }

    function clearAll() {
      currentOperand = '0';
      previousOperand = '';
      operation = undefined;
      updateDisplay();
    }

    function deleteNumber() {
      if (current
```

## OUTPUT
![alt text](<Screenshot 2026-12-07 173128.png>)


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
