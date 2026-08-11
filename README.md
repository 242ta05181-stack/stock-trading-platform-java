# Stock Trading Simulator in Java

A console-based stock trading simulation system developed using Java and Object-Oriented Programming.

This project simulates a basic stock market where users can view market data, buy and sell stocks, track their portfolio, view transaction history, simulate price changes, and save portfolio information.

## Features

* Display simulated market data
* Buy stocks
* Sell stocks
* Track cash balance
* Track owned stocks
* Calculate portfolio value
* View transaction history
* Simulate changes in stock prices
* Save portfolio information to a text file
* Console-based user interface
* Object-oriented design

## Repository Structure

```text
stock-trading-simulator-java/
│
├── StockTradingSimulator.java
└── README.md
```

After using the save option, the program will also create:

```text
portfolio.txt
```

## Technologies Used

* Java
* Object-Oriented Programming
* Classes and Objects
* ArrayList
* Encapsulation
* Methods
* Loops
* Conditional Statements
* File I/O
* Scanner
* Console Input/Output

## Classes Used

### 1. Stock

The `Stock` class represents a stock available in the simulated market.

It stores:

* Stock symbol
* Company name
* Current price

Example:

```text
AAPL - Apple Inc. - $195.50
```

The class also contains methods to get and update the stock price.

### 2. Transaction

The `Transaction` class represents a stock transaction.

It stores:

* Transaction type
* Stock symbol
* Quantity
* Transaction price

A transaction can be either:

```text
BUY
```

or

```text
SELL
```

### 3. Portfolio

The `Portfolio` class manages the user's investment portfolio.

It stores:

* Username
* Available cash
* Owned stocks
* Stock quantities
* Transaction history

The class provides methods for:

* Buying stocks
* Selling stocks
* Displaying the portfolio
* Displaying transaction history
* Saving portfolio information

### 4. StockTradingSimulator

The `StockTradingSimulator` class contains the `main()` method and controls the application.

It provides the main menu and handles user input.

## How the Program Works

When the program starts, a user is created with an initial balance of:

```text
$10,000.00
```

The program contains simulated stocks such as:

```text
AAPL   Apple Inc.    $195.50
MSFT   Microsoft     $420.25
GOOG   Alphabet      $175.80
AMZN   Amazon        $185.40
TSLA   Tesla         $245.75
```

The user can then buy and sell stocks.

When a stock is purchased:

```text
Total Cost = Stock Price × Quantity
```

The purchase amount is deducted from the user's cash balance.

When a stock is sold:

```text
Sale Value = Stock Price × Quantity
```

The sale amount is added to the user's cash balance.

The portfolio value is calculated as:

```text
Portfolio Value = Cash Balance + Value of Owned Stocks
```

## Algorithm

1. Start the program.
2. Create the simulated stock market.
3. Add predefined stocks with their symbols, company names, and prices.
4. Ask the user to enter their name.
5. Create a portfolio with an initial balance of `$10,000`.
6. Display the main menu.
7. If the user selects **Display Market Data**:

   * Display available stocks and their current prices.
8. If the user selects **Buy Stock**:

   * Ask for the stock symbol.
   * Search for the stock.
   * Ask for the quantity.
   * Calculate the total purchase cost.
   * Check whether the user has enough cash.
   * If enough cash is available, add the stock to the portfolio.
   * Deduct the purchase cost from the cash balance.
   * Record the transaction.
9. If the user selects **Sell Stock**:

   * Ask for the stock symbol.
   * Check whether the stock exists in the portfolio.
   * Ask for the quantity.
   * Check whether the user owns enough shares.
   * Calculate the sale value.
   * Add the sale amount to the cash balance.
   * Update the stock quantity.
   * Record the transaction.
10. If the user selects **View Portfolio**:

    * Display available cash.
    * Display owned stocks.
    * Calculate the market value of each holding.
    * Calculate the total portfolio value.
11. If the user selects **Transaction History**:

    * Display all buy and sell transactions.
12. If the user selects **Simulate Market Price Change**:

    * Generate a random price change for each stock.
    * Update the simulated market prices.
13. If the user selects **Save Portfolio**:

    * Save basic portfolio information to `portfolio.txt`.
14. Repeat the menu until the user selects **Exit**.
15. Stop the program.

## Sample Output

### Program Start

```text
====================================
      STOCK TRADING SIMULATOR
====================================
Enter your name: Rahul

========== MAIN MENU ==========
1. Display Market Data
2. Buy Stock
3. Sell Stock
4. View Portfolio
5. View Transaction History
6. Simulate Market Price Change
7. Save Portfolio
8. Exit
===============================
Enter your choice:
```

### Market Data

```text
Enter your choice: 1

========== MARKET DATA ==========
Symbol     Company              Price
------------------------------------------
AAPL       Apple Inc.           $195.50
MSFT       Microsoft            $420.25
GOOG       Alphabet             $175.80
AMZN       Amazon               $185.40
TSLA       Tesla                $245.75
==========================================
```

### Buying a Stock

```text
Enter your choice: 2

Enter stock symbol: AAPL
Enter quantity: 10

Successfully bought 10 shares of AAPL.
```

The cost is:

```text
10 × $195.50 = $1,955.00
```

The remaining cash becomes:

```text
$10,000.00 - $1,955.00 = $8,045.00
```

### Viewing Portfolio

```text
Enter your choice: 4

========== PORTFOLIO ==========
User : Rahul
Cash : $8045.00

Symbol     Quantity   Market Value
AAPL       10         $1955.00

Stock Value : $1955.00
Total Value : $10000.00
===============================
```

### Selling a Stock

```text
Enter your choice: 3

Enter stock symbol: AAPL
Enter quantity: 5

Successfully sold 5 shares of AAPL.
```

### Transaction History

```text
Enter your choice: 5

========== TRANSACTION HISTORY ==========
Type     Symbol     Quantity   Price      Total
BUY      AAPL       10         $195.50    $1955.00
SELL     AAPL       5          $195.50    $977.50
=========================================
```

### Simulating Market Changes

```text
Enter your choice: 6

Updating simulated market prices...
Market prices updated.
```

The stock prices will change randomly to simulate market movement.

## Code Explanation

### ArrayList

`ArrayList` is used to dynamically store:

```java
ArrayList<Stock> market;
```

This stores the stocks available in the simulated market.

The portfolio also uses `ArrayList` to manage stocks and transactions.

### Encapsulation

The classes use `private` variables and public getter/setter methods.

For example:

```java
private double price;

public double getPrice() {
    return price;
}

public void setPrice(double price) {
    this.price = price;
}
```

This protects the stock's data from direct modification.

### Object-Oriented Programming

The project uses several OOP concepts:

* **Class** - `Stock`, `Transaction`, and `Portfolio`
* **Object** - Individual stocks and portfolio objects
* **Encapsulation** - Private fields with methods
* **Abstraction** - Portfolio methods hide the trading calculations
* **Composition** - A portfolio contains stocks and transactions

### Buying Stocks

The `buyStock()` method checks:

1. Whether the quantity is valid.
2. Whether the user has enough cash.
3. Whether the stock already exists in the portfolio.
4. The quantity to add.
5. The transaction to record.

### Selling Stocks

The `sellStock()` method checks:

1. Whether the quantity is valid.
2. Whether the user owns the stock.
3. Whether the user owns enough shares.
4. The quantity to remove.
5. The cash amount to add.
6. The transaction to record.

### Portfolio Performance

The program calculates the current portfolio value using:

```text
Portfolio Value =
Cash Balance + Current Market Value of Stocks
```

When simulated stock prices change, the value of the portfolio can increase or decrease.

## File I/O

The program provides a simple file-saving feature.

When the user selects:

```text
7. Save Portfolio
```

the program creates:

```text
portfolio.txt
```

and saves basic portfolio information.

## How to Run

### Compile

```bash
javac StockTradingSimulator.java
```

### Run

```bash
java StockTradingSimulator
```

## Example Git Commands

Create a Git repository and upload the project:

```bash
git init
git add .
git commit -m "Initial commit - Stock Trading Simulator"
git branch -M main
git remote add origin https://github.com/yourusername/stock-trading-simulator-java.git
git push -u origin main
```

Replace `yourusername` with your GitHub username.

## Future Improvements

* Add real historical stock data through an API
* Add login and multiple users
* Add persistent portfolio loading
* Store complete transaction history in a file
* Add database support using MySQL
* Add profit/loss calculation
* Add percentage return calculation
* Add stock price history
* Add charts
* Add Java Swing or JavaFX GUI
* Add buy/sell timestamps
* Add portfolio performance history



## Author

K. Anu Ananda
