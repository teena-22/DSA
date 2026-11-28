# 🚚 Smart Delivery Route Optimization System

A Python-based project that finds efficient delivery routes and optimizes delivery scheduling using **Graph Algorithms, Dijkstra's Shortest Path Algorithm, and Greedy Approach**.

## 📌 Project Description

The Smart Delivery Route Optimization System is designed to calculate efficient paths between multiple delivery locations and generate an optimized delivery schedule.

The system represents locations as vertices and roads as weighted edges in a graph. It uses Dijkstra's Algorithm to find the shortest path and a Greedy Algorithm to select the nearest delivery location.

It also calculates travel time, service time, delivery deadlines, total distance and visualizes the optimized delivery route.

## 🎯 Objectives

- Represent delivery locations using a weighted graph.
- Find shortest paths using Dijkstra's Algorithm.
- Optimize delivery sequences using a Greedy Approach.
- Calculate total delivery distance and estimated time.
- Check on-time and late deliveries.
- Visualize optimized delivery routes.
- Analyze algorithm performance.

## 🛠️ Technologies Used

- Python 3.9+
- Matplotlib
- CSV
- Graph Data Structure
- Dijkstra's Algorithm
- Greedy Algorithm
- Heap / Priority Queue

## ✨ Features

- View all delivery locations and roads.
- Find shortest paths between locations.
- Generate optimized delivery schedules.
- Add new delivery locations.
- Add or update roads and distances.
- Calculate total route distance.
- Estimate delivery time.
- Check delivery deadlines.
- Generate route visualization.
- Run performance benchmarks.
- Automated testing with UnitTest.

## 📂 Project Structure

```text
Smart-Delivery-Route-Optimization/
│
├── main.py
├── graph.py
├── shortest_path.py
├── scheduling.py
├── visualization.py
├── performance.py
├── tests.py
│
├── data/
│   ├── roads.csv
│   └── deliveries.csv
│
├── output/
│
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Open the project folder**

```bash
cd Smart-Delivery-Route-Optimization
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the application**

```bash
python main.py
```

## 📋 Application Menu

| Option | Description |
|---|---|
| 1 | View Delivery Locations and Roads |
| 2 | Find Shortest Path |
| 3 | Optimize Delivery Schedule |
| 4 | Add a Location |
| 5 | Add or Update a Road |
| 6 | Run Performance Benchmark |
| 7 | Exit |

## 🧠 Algorithms Used

**1. Dijkstra's Algorithm**

Finds the shortest distance between two locations using a weighted graph and a min-priority queue.

Time Complexity: `O((V + E) log V)`

**2. Greedy Algorithm**

Selects the nearest reachable delivery location at each step to generate a practical delivery sequence.

Time Complexity: `O(k² (V + E) log V)`

## 📊 Sample Output

**Shortest Path:**

```text
Depot -> B -> A -> C -> D

Total Distance: 8.00 km
```

**Optimized Delivery Route:**

```text
Depot -> A -> C -> D -> Depot

Total Route Distance: 16.00 km
Estimated Total Time: 0.82 hours
On-time Deliveries: 3/3
```

## 🧪 Testing

The project includes 7 automated test cases covering:

- Shortest path calculation.
- Same source and destination.
- Disconnected graph.
- Invalid locations.
- Invalid road distances.
- Greedy scheduling.
- Unreachable delivery locations.

Run tests:

```bash
python -m unittest tests.py -v
```

**Result:** All 7 test cases passed.

## 🚀 Future Scope

- Real-time GPS tracking.
- Live traffic integration.
- Multiple vehicle management.
- Vehicle capacity management.
- Advanced route optimization.
- Real-world map integration.

## 🎓 Project Information

| Detail | Information |
|---|---|
| Project Name | Smart Delivery Route Optimization System |
| Student Name | Teena Choudhary |
| Roll Number | 2601940036 |
| Submitted To | Ruchi Sharma |
| Programming Language | Python |
| Subject | Data Structures and Algorithms |

## 📝 Conclusion

This project demonstrates the practical application of graph data structures, shortest path algorithms and greedy optimization techniques to solve delivery routing problems.

It provides an integrated Python-based solution for route planning, delivery scheduling, visualization and performance analysis.

---

⭐ If you find this project useful, feel free to explore the repository!
