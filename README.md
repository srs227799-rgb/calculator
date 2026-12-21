# Ex.No:06 JavaScript Calculator
## Date:03-12-2026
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
### index.html
```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Professional Calculator</title>

    <link rel="stylesheet" href="style.css">
    <script src="script.js" defer></script>
</head>

<body>

    <main class="calculator">

        <header class="header">
            <div>
                <h1>Calculator</h1>
                <p>Professional Edition</p>
            </div>
            <span class="status">ONLINE</span>
        </header>

        <section class="screen">
            <div id="expression" class="expression"></div>
            <div id="display" class="display">0</div>
        </section>

        <section class="keypad" id="keypad">

            <button class="utility" data-action="clear">AC</button>
            <button class="utility" data-action="delete">DEL</button>
            <button class="utility" data-value="(">(</button>
            <button class="operator" data-value="/">÷</button>

            <button data-value="7">7</button>
            <button data-value="8">8</button>
            <button data-value="9">9</button>
            <button class="operator" data-value="*">×</button>

            <button data-value="4">4</button>
            <button data-value="5">5</button>
            <button data-value="6">6</button>
            <button class="operator" data-value="-">−</button>

            <button data-value="1">1</button>
            <button data-value="2">2</button>
            <button data-value="3">3</button>
            <button class="operator" data-value="+">+</button>

            <button data-value="%">%</button>
            <button data-value="0">0</button>
            <button data-value=".">.</button>
            <button class="operator" data-value=")">)</button>

            <button class="equal" data-action="calculate">=</button>

        </section>

        <footer>
            <p>Precision • Performance • Simplicity</p>
        </footer>

    </main>

</body>
</html>
```
### style.css
```
:root {
    --background: #0b1020;
    --calculator: #151d32;
    --screen: #0b1327;
    --button: #202b43;
    --text: #ffffff;
    --muted: #8b9bb5;
    --primary: #4f8cff;
    --operator: #263d65;
    --danger: #573044;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    background:
        radial-gradient(circle at top left, #1e3260, transparent 40%),
        var(--background);
    font-family: Arial, sans-serif;
    color: var(--text);
}

.calculator {
    width: 100%;
    max-width: 390px;
    padding: 25px;
    border: 1px solid #293957;
    border-radius: 24px;
    background: var(--calculator);
    box-shadow: 0 25px 70px rgba(0, 0, 0, 0.45);
}

.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 25px;
}

.header h1 {
    font-size: 24px;
    letter-spacing: 0.5px;
}

.header p {
    margin-top: 5px;
    color: var(--muted);
    font-size: 12px;
}

.status {
    padding: 7px 10px;
    border-radius: 20px;
    background: #173d35;
    color: #4be0a0;
    font-size: 10px;
    font-weight: bold;
}

.screen {
    min-height: 125px;
    padding: 20px;
    margin-bottom: 20px;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    align-items: flex-end;
    overflow: hidden;
    border-radius: 16px;
    background: var(--screen);
}

.expression {
    width: 100%;
    min-height: 25px;
    text-align: right;
    color: var(--muted);
    font-size: 15px;
    overflow-wrap: anywhere;
}

.display {
    width: 100%;
    margin-top: 10px;
    text-align: right;
    font-size: clamp(30px, 8vw, 38px);
    font-weight: bold;
    overflow-wrap: anywhere;
}

.keypad {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
}

button {
    min-width: 0;
    height: 62px;
    border: 1px solid transparent;
    border-radius: 13px;
    background: var(--button);
    color: var(--text);
    font-size: 20px;
    font-weight: 600;
    cursor: pointer;
    transition: 0.2s;
}

button:hover {
    transform: translateY(-2px);
    background: #34445f;
}

button:active {
    transform: scale(0.96);
}

button:focus-visible {
    outline: 2px solid var(--primary);
    outline-offset: 3px;
}

.utility {
    background: var(--danger);
    color: #ff9eae;
}

.operator {
    background: var(--operator);
    color: #8bb8ff;
}

.equal {
    grid-column: span 4;
    background: var(--primary);
    color: white;
    font-size: 25px;
}

.equal:hover {
    background: #3475ec;
}

footer {
    margin-top: 20px;
    text-align: center;
    color: var(--muted);
    font-size: 11px;
}

@media (max-width: 400px) {
    .calculator {
        padding: 18px;
    }

    .keypad {
        gap: 9px;
    }

    button {
        height: 55px;
    }
}
```

### script.js

```
"use strict";

class ExpressionParser {

    constructor(expression) {
        this.expression = expression;
        this.tokens = this.tokenize(expression);
        this.position = 0;
    }

    tokenize(expression) {

        const tokens = expression.match(
            /\d+(?:\.\d*)?|\.\d+|[+\-*/()%]/g
        );

        if (!tokens || tokens.join("") !== expression.replace(/\s/g, "")) {
            throw new Error("Invalid expression");
        }

        return tokens;
    }

    current() {
        return this.tokens[this.position];
    }

    consume() {
        return this.tokens[this.position++];
    }

    parse() {

        const result = this.parseExpression();

        if (this.position < this.tokens.length) {
            throw new Error("Unexpected input");
        }

        if (!Number.isFinite(result)) {
            throw new Error("Invalid result");
        }

        return result;
    }

    parseExpression() {

        let value = this.parseTerm();

        while (this.current() === "+" || this.current() === "-") {

            const operator = this.consume();
            const right = this.parseTerm();

            value = operator === "+"
                ? value + right
                : value - right;
        }

        return value;
    }

    parseTerm() {

        let value = this.parseUnary();

        while (["*", "/"].includes(this.current())) {

            const operator = this.consume();
            const right = this.parseUnary();

            if (operator === "/" && right === 0) {
                throw new Error("Cannot divide by zero");
            }

            value = operator === "*"
                ? value * right
                : value / right;
        }

        return value;
    }

    parseUnary() {

        if (this.current() === "+") {
            this.consume();
            return this.parseUnary();
        }

        if (this.current() === "-") {
            this.consume();
            return -this.parseUnary();
        }

        return this.parsePostfix();
    }

    parsePostfix() {

        let value = this.parsePrimary();

        while (this.current() === "%") {
            this.consume();
            value = value / 100;
        }

        return value;
    }

    parsePrimary() {

        const token = this.current();

        if (token === "(") {

            this.consume();

            const value = this.parseExpression();

            if (this.current() !== ")") {
                throw new Error("Missing closing bracket");
            }

            this.consume();

            return value;
        }

        if (token === undefined) {
            throw new Error("Incomplete expression");
        }

        if (/^(?:\d+\.?\d*|\.\d+)$/.test(token)) {
            this.consume();
            return Number(token);
        }

        throw new Error("Invalid number");
    }
}


class Calculator {

    constructor() {

        this.expression = "";

        this.display = document.getElementById("display");
        this.expressionDisplay = document.getElementById("expression");
        this.keypad = document.getElementById("keypad");

        this.completed = false;

        this.init();
    }

    init() {

        this.keypad.addEventListener("click", (event) => {

            const button = event.target.closest("button");

            if (!button) return;

            const action = button.dataset.action;
            const value = button.dataset.value;

            if (action === "clear") {
                this.clear();
            }
            else if (action === "delete") {
                this.delete();
            }
            else if (action === "calculate") {
                this.calculate();
            }
            else if (value !== undefined) {
                this.append(value);
            }
        });

        document.addEventListener("keydown", (event) => {
            this.handleKeyboard(event);
        });

        this.updateDisplay();
    }

    append(value) {

        const operators = ["+", "-", "*", "/"];

        if (this.completed) {

            if (!operators.includes(value) && value !== "%") {
                this.expression = "";
            }

            this.completed = false;
        }

        if (value === ".") {
            const currentNumber = this.expression.split(/[+\-*/()%]/).pop();

            if (currentNumber.includes(".")) return;

            if (currentNumber === "") {
                value = "0.";
            }
        }

        const last = this.expression.slice(-1);

        if (operators.includes(value) && operators.includes(last)) {
            this.expression = this.expression.slice(0, -1);
        }

        this.expression += value;

        this.updateDisplay();
    }

    clear() {

        this.expression = "";
        this.completed = false;

        this.updateDisplay();
    }

    delete() {

        this.expression = this.expression.slice(0, -1);
        this.completed = false;

        this.updateDisplay();
    }

    calculate() {

        if (!this.expression) return;

        try {

            const parser = new ExpressionParser(this.expression);
            const result = parser.parse();

            const formatted = Number(result.toPrecision(12)).toString();

            this.expressionDisplay.textContent = this.expression + " =";
            this.expression = formatted;
            this.completed = true;

            this.display.textContent = formatted;

        } catch (error) {

            this.expressionDisplay.textContent = error.message;
            this.display.textContent = "Error";

            this.expression = "";
            this.completed = false;
        }
    }

    updateDisplay() {

        this.display.textContent = this.expression || "0";
        this.expressionDisplay.textContent = "";
    }

    handleKeyboard(event) {

        const key = event.key;

        if (/^[0-9.+\-*/()%]$/.test(key)) {

            event.preventDefault();
            this.append(key);

        } else if (key === "Enter" || key === "=") {

            event.preventDefault();
            this.calculate();

        } else if (key === "Backspace") {

            event.preventDefault();
            this.delete();

        } else if (key === "Escape") {

            this.clear();
        }
    }
}

document.addEventListener("DOMContentLoaded", () => {
    new Calculator();
});
## OUTPUT
```
<img width="1807" height="908" alt="image" src="https://github.com/user-attachments/assets/f8aa0ebd-4ec7-48c9-b8f3-255a6cfebaa7" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
