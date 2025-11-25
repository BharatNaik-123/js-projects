# 🌍 Currency Converter

A simple, responsive currency converter web app built with **HTML, CSS, and JavaScript**.  
It lets you convert money between different currencies using live exchange rates and shows country flags for selected currencies.

---

## ✨ Features

- 🔄 Convert from one currency to another (e.g., USD → INR)
- 🌐 Uses **live exchange rates** from a public API
- 🚩 Automatically updates **country flags** when you change currencies
- 🔁 Default selection: `USD` → `INR`
- 🧮 Handles invalid / empty input by defaulting to `1`

---

## 🧱 Tech Stack

- **HTML** – structure
- **CSS** – styling
- **JavaScript (Vanilla)** – logic
  - `fetch()` API for HTTP requests
- **APIs used**
  - Currency API: `https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies`
  - Flags API: `https://flagsapi.com/`

---

## 📂 Project Structure (example)

```bash
.
├── index.html
├── style.css
├── script.js          # contains the JavaScript shown below
└── countryList.js     # contains mapping from currency code -> country code
