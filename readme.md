# C++ Limit Order Book

A simulated financial trading engine that matches buy and sell orders. This project implements the core logic found in real-world stock exchanges.

### Key Features
* **Matching Engine:** Automatically pairs buyers and sellers based on **Price-Time Priority**.
* **Order Management:** Handles standard limit orders (**Good Till Cancel**) and aggressive immediate orders (**Fill and Kill**).
* **Market Depth:** Maintains a real-time book of all active bids and asks, aggregated by price level.
* **Trade Execution:** Processes partial fills and updates the order book state dynamically.