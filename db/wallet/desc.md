# Wallet Ledger: How It Works & Failure Guarantees

---

## 1. Normal Money Movement Flow (Happy Path)

Every money movement (deposit, transfer, withdrawal) runs inside **one SQL transaction** (`BEGIN` $\rightarrow$ `COMMIT`):

1. **Create the receipt (`transactions`):**
   Insert 1 row describing the movement (e.g., `"Transfer $20 from Alice to Bob"`).
2. **Record both sides (`entries`):**
   Insert at least 2 rows using minor units (cents/subunits):
   * **Line 1:** Debit source account (`2000`)
   * **Line 2:** Credit destination account (`2000`)
3. **Commit (`COMMIT`):**
   PostgreSQL verifies that debits equal credits (`+2000 - 2000 = 0`) and saves everything atomically.
4. **Read balance (`account_balances` view):**
   Queries sum all entries per account:
   * Entry matches `normal_balance` $\rightarrow$ **adds** to balance (`+amount`)
   * Entry is opposite of `normal_balance` $\rightarrow$ **subtracts** from balance (`-amount`)

---

## 2. When the Database Rejects & Rolls Back (Auto-Refund / Protection)

If **any** rule below is violated, PostgreSQL aborts the transaction, rolls back every row, and **no money moves**:

| Failure Case | What Happened | DB Guardrail That Blocks It |
| :--- | :--- | :--- |
| **Unbalanced math** | Debits $\neq$ Credits (e.g., debited `$20`, credited `$15`) | `check_transaction_balanced()` at `COMMIT` |
| **Empty transaction** | A row in `transactions` has `0` rows in `entries` | `check_transaction_balanced()` at `COMMIT` |
| **Wrong currency** | Trying to post an `EUR` entry into a `USD` account | Composite FK `(account_id, currency)` |
| **Zero or negative amount** | Inserting `amount <= 0` into `entries` | `CHECK (amount > 0)` |
| **Invalid currency code** | Currency is not 3 uppercase letters (e.g., `"usd"`, `"US"`) | `CHECK (currency ~ '^[A-Z]{3}$')` |
| **Editing or deleting history** | Any `UPDATE` or `DELETE` on `transactions` or `entries` | `forbid_ledger_changes()` trigger |

---

## 3. How to Return Money After a Completed Transaction (Reversal)

Because `UPDATE` and `DELETE` are permanently blocked, you **never** edit a past mistake. To refund or reverse a committed transaction:

1. Open a new SQL transaction (`BEGIN`).
2. Insert a **new** row in `transactions` (e.g., `"Reversal of tx <original_id>"`).
3. Insert new `entries` with the **exact same amounts** but **flipped directions** (`debit` $\leftrightarrow$ `credit`).
4. `COMMIT` — both wallets return to their exact prior balances while preserving the full audit trail.