# Courier Delivery Optimizer in C++

Plans a courier's deliveries in a small neighbourhood by combining **Dijkstra's shortest path** with the **0/1 knapsack** problem. Lists and graphs are implemented from scratch.

Coursework for **Algorithm Design and Analysis** (Quiz 2), Computer Engineering, Harran University, Fall 2022–2023.

## The problem

A courier enters the neighbourhood at 10:00 and has 60 minutes to deliver packages to 8 homes:

- The vehicle holds 200 cm³, so not every package fits in one trip.
- The courier travels at 5 m/s, and each delivery takes 120 seconds.
- The courier earns 1% of the value of each delivered package.

The goal is to choose packages and routes that earn the most commission.

## How it works

1. `MahalleBilgisi.txt` (distance matrix) is loaded into a weighted graph.
2. Dijkstra computes the shortest distance between every pair of locations.
3. `PaketBilgisi.txt` (home, item, volume, value) is loaded.
4. A knapsack step picks the packages for each trip, and the courier delivers them until the packages or the time run out.

## Files

| File | Purpose |
|------|---------|
| `main.cpp` | Loads the data and starts the simulation |
| `Graph.h/.cpp` | Weighted graph and Dijkstra |
| `Kurye.h/.cpp` | Courier: knapsack selection, delivery loop, report |
| `Paket.h/.cpp` | Package data |
| `List.h/.cpp`, `Node.h` | Templated linked list |
| `Algoritma Tasarımı ve Analizi Kısa Sınav 2.pdf` | Assignment brief (Turkish) |

## Build

```bash
g++ main.cpp -o courier
./courier
```

Compile only `main.cpp`; it includes the other source files.

## Known issues

- `List::operator=` and `Kurye::runKurye` can reach their end without a `return`. Recent GCC versions turn this into a crash after the distance table is printed.
- The input files need LF line endings on Linux and macOS. Convert them with `sed -i 's/\r$//' *.txt` if you see a `stoi` error.
