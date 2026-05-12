# 🚴‍♂️ Food Delivery Routing Optimization System (DSA)

An optimized routing system that simulates and calculates the most efficient delivery paths for a food delivery service in a grid-based city map. The project represents the city as a graph and utilizes **Dijkstra's Shortest Path Algorithm** to minimize total delivery times from restaurants to customers.

---

## 🚀 Features

- **Grid Graph Representation**: Models a city of size $N \times N$ where nodes represent locations (intersections, restaurants, delivery addresses) and edges represent connecting roads.
- **Dijkstra's Routing Engine**: Custom-implemented Dijkstra's algorithm to find the optimal shortest path between any source (Restaurant) and destination (Customer location).
- **Multi-Restaurant & Multi-Order Simulation**: Supports multiple restaurants operating simultaneously, each handling multiple customer orders.
- **File-Driven Interface**: Automatically parses complex configurations from input files (`input.txt`) and writes the calculated optimal travel times to output files (`output_debug.txt`).
- **Interactive Graph Debugging**: Features dynamic visual/text printing of the grid graph and calculated routing paths to verify algorithm correctness.

---

## 🛠️ System Architecture & DSA Entities

The project is built entirely in **standard C++** without external library dependencies, emphasizing core DSA concepts:

### 1. Key Data Structures
- **`Node`**: Represents a coordinate point `(x, y)` in the city grid with a unique ID.
- **`EDGE`**: Models the bidirectional road connecting two nodes (`u` and `v`) with a specific cost/weight.
- **`Restaurant`**: Stores name, location on the grid, and a list of active orders to be processed.
- **`Route`**: Stores the sequenced path of nodes traversed during a delivery.

### 2. Core Routing Engine
- **`dijkstra_ALGO`**: Evaluates the shortest distance on the grid. It dynamically tracks distance states using a distance array, a parent pointer array for route reconstruction, and a visited set to avoid redundant computation.
- **Grid Generator**: Automatically wires adjacent nodes together with uniform weight (`1`) to establish the baseline city grid layout.

---

## 📂 Project Structure

```bash
├── 22i-1978_22i-1891_22i_1931_B.cpp  # Main routing logic & application entry point
├── input.txt                          # Input test-case file containing grid & order info
├── output_debug.txt                   # Output file showing the optimized route times
├── .gitignore                         # Standard ignores for C++ builds & IDEs
└── README.md                          # Project documentation
```

---

## 💻 Getting Started

### Prerequisites
Make sure you have a C++ compiler installed (such as `g++` or any standard C++ IDE like VS Code or Visual Studio).

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/Food-Delivery-Routing-Optimization-DSA.git
cd Food-Delivery-Routing-Optimization-DSA
```

### 2. Prepare the Input File
Ensure an `input.txt` file is present in the working directory. The file should adhere to the following format:
```text
[Number of Test Cases]
[Grid Size N] [Intersection/Road Density I] [Number of Restaurants R]
[Restaurant_1_Name] [Location_ID] [Number_of_Orders]
[Order_1_ID] [Order_1_X] [Order_1_Y]
...
```

### 3. Compile and Run
Using any terminal or command prompt:

**Compile:**
```bash
g++ -std=c++17 22i-1978_22i-1891_22i_1931_B.cpp -o FoodDeliveryOptimizer
```

**Run:**
```bash
./FoodDeliveryOptimizer
```

### 4. Check Output
The program will output the path details and grid graph structure to the console, and write the final calculated cumulative routing times to `output_debug.txt`.

---

## 📝 Input/Output Example

### `input.txt` (Example)
```text
1
5 8 1
FastFoodExpress 12 2
101 2 2
102 4 4
```

### Console Debug View
```text
Grid Graph Representation:
Node 0 Neighbors: 5 1 
Node 1 Neighbors: 6 2 
...
Route numNodes: 3
Route nodes: 12 7 2 
...
```

---

## 👥 Contributors

This project was developed as a collaborative Data Structures & Algorithms (DSA) project by:
- **Umer Imran** (`22I-1891`)
- **Umar Farooq** (`22I-1978`)
- **Muhammad Suleman** (`22I-1931`)