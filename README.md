# ATM Project – README

This project simulates a simple **ATM (Automated Teller Machine)** system using Python. It includes features such as PIN authentication, balance checking, withdrawal, deposit, and transaction history.


# Features

# 1. **PIN Verification**

* The program prompts the user for a PIN.
* Grants access only if the entered PIN matches the stored PIN.
* Denies access after incorrect attempts.

# 2. **Check Account Balance**

* Displays the current balance of the user.

# 3. **Cash Withdrawal**

* Allows the user to withdraw a valid amount.
* Checks for:

  * Sufficient balance
  * Valid input amount
* Updates the account balance accordingly.

# 4. **Deposit Amount**

* Users can deposit money into their account.
* Balance is updated after the deposit.

# 5. **Transaction History**

* Stores and displays the list of user transactions.
* Includes withdrawals, deposits, and balance checks.

# 6. **Exit Option**

* User can exit the ATM session safely.

#  How the Program Works

1. User enters PIN.
2. If authentication is successful, the menu is displayed:

   * 1. Check Balance
   * 2. Withdraw
   * 3. Deposit
   * 4. Transaction History
   * 5. Exit
3. User selects an option.
4. Program executes the corresponding function.
5. Loop continues until the user selects **Exit**.


#  File Information

* The original file is: **ATM.ipynb**
* This README describes the project structure and functionality.


# Example Functions (based on your notebook)

- pin()              → Handles PIN input and validation
- menu()             → Displays the ATM menu
- checkBalance()     → Shows current balance
- withdrawMoney()    → Allows money withdrawal
- depositMoney()     → Allows depositing funds
- showTransactions() → Prints past transactions



