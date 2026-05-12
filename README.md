# Tug of War — Digital Logic Circuit 🔴🟢

A fully functional two-player Tug of War game implemented as a 
digital logic circuit, designed and simulated in Proteus. Built 
entirely from 74-series ICs — no microcontroller, no software. 
Pure hardware logic.

---

## How it works

Two players each have a push button. Every press shifts the 
"tug" one position in their favour. The first player to pull 
the indicator to their end wins. A Schmitt Trigger on each 
button eliminates switch bounce for clean, reliable input.

---

## Components used

| Component | Function |
|---|---|
| 74191 (4-bit up/down counter) | Tracks tug position — counts up or down based on which player presses |
| 74123 (monostable multivibrator) | Generates a clean pulse on each button press |
| 7415 (Schmitt Trigger) | Debounces button inputs to prevent false counts |
| AND / OR / NOT gates | Win condition detection logic |
| LEDs | Visual display of current tug position and win state |
| Push buttons

---

## Simulation

Designed and verified in **Proteus Design Suite**. The simulation 
confirms correct counting, debounce behaviour, and win detection 
across all edge cases.

![Circuit simulation](simulation.png)

---

## Key concepts demonstrated

- Sequential logic design with up/down counters (74191)
- Monostable multivibrator timing (74123)
- Switch debounce using Schmitt Trigger (7415)
- Combinational win-condition logic (AND/OR/NOT gates)
- LED output driving from logic gates
- Full IC-level system design: requirements → schematic → simulation

---

## Tools

- Proteus Design Suite 8.17(simulation and schematic)

---

## Author

Jawad Ahmed
🔗 [LinkedIn](https://linkedin.com/in/jawad-ahmed-a80b33327)
