# 🚀 Binance Futures Testnet Trading Bot

A clean, production-style Python CLI application for placing orders on **Binance Futures Testnet (USDT-M)**.

Built as part of a technical assessment to demonstrate:
- ✅ Structured architecture
- ✅ Input validation
- ✅ Logging & error handling
- ✅ Clean CLI UX

---

## ⚡ Quick Highlights

- 🟢 Supports **MARKET, LIMIT, and STOP (stop-limit)** orders
- 🔁 Supports **BUY and SELL**
- 🧠 Strong **input validation layer**
- 🧾 Detailed **order request + response output**
- 📊 Logging to file + console
- 💻 Dual CLI modes:
  - Flag-based (scriptable)
  - Interactive (guided prompts)

---

## 🧱 Architecture

```
trading_bot/
├── bot/
│   ├── client.py        # Binance API client
│   ├── orders.py        # Order creation & execution
│   ├── validators.py    # Input validation
│   └── logging_config.py
├── cli.py               # CLI entry point
├── logs/                # Execution logs
├── .env.example
├── requirements.txt
```

👉 Clear separation between:
- API layer
- Business logic
- CLI layer

---

## 🎯 Example Commands

```bash
# MARKET order
python cli.py place --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001

# LIMIT order
python cli.py place --symbol ETHUSDT --side SELL --type LIMIT --quantity 0.01 --price 3200

# STOP-LIMIT order (Bonus)
python cli.py place --symbol BTCUSDT --side BUY --type STOP --quantity 0.001 --price 85000 --stop-price 84500
```

---

## 🧪 Sample Output

```
✓ Order FILLED successfully!

Order ID: 4751823910
Status: FILLED
Executed Qty: 0.001
Avg Price: 83412.5
```

---

## 📊 Logging

- File: `logs/trading_bot.log`
- Includes:
  - API requests
  - responses
  - errors

---

## ⚠️ Assumptions

- Testnet only (USDT-M)
- GTC orders
- No position tracking

---

## 💡 Bonus Features Implemented

- ✅ Stop-Limit Orders
- ✅ Interactive CLI Mode
- ✅ Structured Logging

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
cp .env.example .env
# add API keys

python cli.py
```

---

## 📌 Notes

This project focuses on **clean engineering practices**, not just functionality.

---
