

# 🏦 TrustBrige Smart Contract

A secure **TrustBridge** implemented in [Clarity](https://docs.stacks.co/docs/write-smart-contracts/clarity-language), allowing users to **deposit and withdraw STX** while enabling the **contract owner** to pause or resume all operations in emergencies.

---

## 📘 Overview

This smart contract allows:

* Users to **deposit** and **withdraw** STX securely.
* The **contract owner** to **pause/unpause** the vault (emergency stop mechanism).
* The system to track **user balances**, **deposit history**, and **total deposits** in real time.

It follows best practices such as:

* ✅ **Checks–effects–interactions** pattern
* ✅ **Owner-only** access control
* ✅ **Comprehensive error handling**
* ✅ **Deposit tracking with per-user history**

---

## ⚙️ Features

| Feature                | Description                                                                                         |
| ---------------------- | --------------------------------------------------------------------------------------------------- |
| 💰 **Deposit STX**     | Users can deposit STX into the contract safely.                                                     |
| 💸 **Withdraw STX**    | Users can withdraw their funds anytime (if not paused).                                             |
| 🧾 **Deposit History** | Every deposit is recorded with amount, block height, and timestamp (using block height as a proxy). |
| 🔒 **Pause & Unpause** | Owner can pause or unpause the contract in emergencies.                                             |
| 🧮 **Total Tracking**  | Tracks all deposits and per-user balances.                                                          |

---

## 🧩 Contract Structure

### **Constants**

| Constant         | Description                                                                                         |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| `contract-owner` | The deploying wallet (owner of the contract).                                                       |
| `err-*`          | Error codes for various invalid operations (e.g., unauthorized access, insufficient balance, etc.). |

### **Data Variables**

| Variable          | Type   | Description                               |
| ----------------- | ------ | ----------------------------------------- |
| `contract-paused` | `bool` | Indicates whether the contract is paused. |
| `total-deposits`  | `uint` | Tracks total STX held in the contract.    |

### **Data Maps**

| Map                  | Key                                     | Value                                                   | Description                                |
| -------------------- | --------------------------------------- | ------------------------------------------------------- | ------------------------------------------ |
| `user-balances`      | `principal`                             | `uint`                                                  | Maps each user to their STX balance.       |
| `deposit-history`    | `{ user: principal, deposit-id: uint }` | `{ amount: uint, block-height: uint, timestamp: uint }` | Records every user deposit.                |
| `user-deposit-count` | `principal`                             | `uint`                                                  | Tracks number of deposits a user has made. |

---

## 🚀 Public Functions

### `deposit (amount uint)`

Deposit STX into the vault.

**Logic:**

* Requires contract not paused.
* Requires `amount > 0`.
* Transfers STX from sender to the contract.
* Updates user balance, deposit count, total deposits, and stores deposit record.

**Returns:** `(ok amount)`
**Errors:**

* `err-contract-paused` (`u103`)
* `err-invalid-amount` (`u102`)

---

### `withdraw (amount uint)`

Withdraw STX from the vault.

**Logic:**

* Requires contract not paused.
* Requires sufficient balance.
* Updates state before transfer (checks–effects–interactions).
* Transfers STX to the user.

**Returns:** `(ok amount)`
**Errors:**

* `err-contract-paused` (`u103`)
* `err-invalid-amount` (`u102`)
* `err-insufficient-balance` (`u101`)
* `err-transfer-failed` (`u104`)

---

### `pause-contract`

Pause all contract operations (owner only).

**Returns:** `(ok true)`
**Errors:**

* `err-owner-only` (`u100`)
* `err-already-paused` (`u105`)

---

### `unpause-contract`

Resume all contract operations (owner only).

**Returns:** `(ok true)`
**Errors:**

* `err-owner-only` (`u100`)
* `err-not-paused` (`u106`)

---

## 📖 Read-Only Functions

| Function                                 | Description                                        | Returns                                  |
| ---------------------------------------- | -------------------------------------------------- | ---------------------------------------- |
| `get-balance (user)`                     | Returns a user’s balance.                          | `(ok uint)`                              |
| `is-paused`                              | Checks if contract is paused.                      | `(ok bool)`                              |
| `get-total-deposits`                     | Returns total STX held in the vault.               | `(ok uint)`                              |
| `get-deposit-history (user, deposit-id)` | Returns details for a specific user deposit.       | `(ok {amount, block-height, timestamp})` |
| `get-deposit-count (user)`               | Returns number of deposits for a user.             | `(ok uint)`                              |
| `is-contract-owner (caller)`             | Checks if a given principal is the contract owner. | `(ok bool)`                              |

---

## 🧠 Error Codes

| Code   | Constant                   | Meaning                                   |
| ------ | -------------------------- | ----------------------------------------- |
| `u100` | `err-owner-only`           | Caller is not the contract owner.         |
| `u101` | `err-insufficient-balance` | User doesn’t have enough STX to withdraw. |
| `u102` | `err-invalid-amount`       | Deposit or withdrawal amount is invalid.  |
| `u103` | `err-contract-paused`      | Contract is currently paused.             |
| `u104` | `err-transfer-failed`      | STX transfer failed.                      |
| `u105` | `err-already-paused`       | Contract already paused.                  |
| `u106` | `err-not-paused`           | Contract already active.                  |

---

## 🧪 Example Usage (Clarinet REPL)

```clojure
;; Deposit 100 STX
(contract-call? .vault deposit u100000000)

;; Check your balance
(contract-call? .vault get-balance tx-sender)

;; Withdraw 50 STX
(contract-call? .vault withdraw u50000000)

;; Pause contract (owner only)
(contract-call? .vault pause-contract)

;; Unpause contract
(contract-call? .vault unpause-contract)
```

---

## 🛡️ Security Notes

* The **owner** is the deploying address (`tx-sender` at deployment).
* Contract follows the **checks–effects–interactions** pattern to prevent reentrancy.
* All sensitive operations (pause/unpause) are **restricted to the owner**.
* The timestamp uses **`stacks-block-height`** as a proxy for block time.

---

## 📜 License

This project is open-source and available under the **MIT License**.

