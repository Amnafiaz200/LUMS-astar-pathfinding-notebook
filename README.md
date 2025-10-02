# A* Pathfinding on LUMS Campus (Jupyter Notebook)

This project demonstrates how to use the **A\*** search algorithm to calculate the shortest walking path between the **Suleman Dawood School of Business (SDSB)** and the **Syed Babar Ali School of Science and Engineering (SSE)** on the **LUMS campus**, Lahore.  
It is implemented in a **Jupyter Notebook** and uses **real map data** from **OpenStreetMap** via the `osmnx` library.

## 🚀 Features
- Download and visualize the **LUMS campus walkable network**.
- Implement the **Haversine distance heuristic** for A\*.
- Compute the shortest path between SDSB and SSE.
- Show the path, number of intersections, and total distance.
- Visualise the route on a map with `matplotlib`.

## 🛠️ Technologies Used
- Python 3  
- Jupyter Notebook  
- [OSMnx](https://github.com/gboeing/osmnx)  
- [NetworkX](https://networkx.org/)  
- Matplotlib  

## 📦 Installation
Clone the repository:
```bash
git clone https://github.com/your-username/astar-lums-campus-jupyter.git
cd astar-lums-campus-jupyter
Install dependencies:
pip install -r requirements.txt

Or manually:
pip install osmnx networkx matplotlib jupyter

▶️ How to Run
Start Jupyter Notebook:
jupyter notebook
Open the notebook file:
astar_lums.ipynb
Run all cells (Kernel > Restart & Run All) to:

Download the map
Run the A* algorithm
See the shortest path between SDSB and SSE
Visualize the route on the campus map

📸 Example Output
Nearest node to SDSB: 123456
Nearest node to SSE: 789012
Path: ['SDSB', ..., 'SSE']
Distance (m): 350.45
Number of intersections in path: 12
Total route distance: 356.78 meters

(Add a screenshot or route visualisation here)

📚 Algorithm Overview

A* minimizes f(n) = g(n) + h(n)
g(n): True cost from start to node n
h(n): Haversine distance to goal
The Haversine heuristic is admissible (never overestimates distance).

🤝 Contributing
Contributions are welcome!
