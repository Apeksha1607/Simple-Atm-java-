

# Simple ATM Java Program

A basic Java console application simulating an ATM system with multiple accounts. Users can deposit money, withdraw funds (with PIN verification), check their balance, and exit.

## Features

* Supports creation of multiple bank accounts with unique account numbers.
* Secure withdrawal with PIN authentication.
* Deposit funds into the account.
* Check current account balance.
* Menu-driven user interface for interaction.

## How to Run

1. Ensure Java (JDK 8 or newer) is installed.
2. Compile the program:

```bash
javac atm/simpleATM.java
```

3. Run the program:

```bash
java atm.simpleATM
```

4. Follow the on-screen prompts to create accounts and perform operations.

## How it Works

* The program creates 3 accounts with user-provided PINs and initial balances.
* Users select an account number (1 to 3) to access.
* Once logged in, the user can:

  * Deposit money.
  * Withdraw money after entering the correct PIN.
  * Check balance.
  * Exit the program.

## Sample Interaction

```
Enter pin code and initial balance for account 1:
1234 1000
Account created with account number: 1
Enter pin code and initial balance for account 2:
5678 5000
Account created with account number: 2
Enter pin code and initial balance for account 3:
0000 750

Enter account number to access (1-3):
2

Menu
1. Deposit
2. Withdraw
3. Check Balance
4. Exit
Enter your choice: 2
Enter your PIN:
5678
Enter amount to withdraw:
1000
Withdrawal successful.

Menu
1. Deposit
2. Withdraw
3. Check Balance
4. Exit
Enter your choice: 3
Balance is 4000.0
```

## Code Highlights

* Class `simpleATM` with private fields: account number, PIN, and balance.
* Static `acc_cnt` for unique account numbering.
* Methods for deposit, withdrawal (with PIN check), and balance display.
* Exception handling for invalid inputs such as negative amounts or insufficient funds.
* `main` method manages account creation and user interaction loop.

## Notes

* PIN is required only for withdrawals.
* Withdrawal and deposit amounts must be positive.
* Insufficient balance or invalid PIN produce error messages.

## License

This project is open source and free to use.

---
