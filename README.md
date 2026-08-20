# 🌐 Interactive Network Routing Simulator

[![React Version](https://img.shields.io/badge/react-%2320232a.svg?style=flat-square&logo=react&logoColor=%2361DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

A professional, visual simulation tool built to model computer networks and data packets routing pathfinding. The application allows users to build custom network topologies, edit connections in real-time, toggle node failures, inspect next-hop routing tables, and run animated packet transmission simulations.

---

## ✨ Features

*   **Interactive Node Canvas:** Drag, drop, and arrange routers (`Router A` through `Router Z`) in a responsive grid viewport.
*   **Weighted Connections:** Connect routers with custom latency weights (`ms`) representing real-world transmission delays.
*   **Dijkstra's Pathfinding:** Automatically calculate and highlight the shortest (lowest latency) path between any source and destination.
*   **Dynamic Next-Hop Routing Tables:** Displays a live routing table updated on-the-fly detailing minimum cost and the next immediate hop for every router in the network.
*   **Failure & Recovery Simulation:** Kill nodes (toggle failure status to `DOWN`) and watch Dijkstra dynamically reroute packets around the dead nodes.
*   **Packet Simulation Logs:** Watch data packets travel hop-by-hop along the path with delayed animation and interactive success/failure reports.
*   **Custom Modals:** Fully custom async overlay modals for inputs, confirmations, and alerts instead of basic browser alert dialogs.

---

## 📖 The Core Concepts (Explained Simply)

### 1. How Dijkstra's Algorithm Works
Dijkstra's algorithm functions like a GPS mapping system for network data:
*   It starts at the chosen **Source Router** with a cost of `0` and sets all other nodes to `infinity`.
*   It checks the latency of all direct connections.
*   It continually steps forward through the node with the absolute lowest accumulated latency.
*   **The Result:** It picks the path with the *smallest sum of latencies*, even if it has more physical hops than a direct, slow highway.

### 2. The Routing Table & Next Hop
A router does not need to know the entire path to a destination. Instead, it checks its **Routing Table** to find the **Next Hop** (the next immediate post office on the route).
*   **Router:** The target destination node.
*   **Minimum Latency:** The absolute fastest time it takes to get to that destination from the source.
*   **Next Hop:** The immediate next router the current router should pass the packet to. Once the packet reaches the next hop, that router checks *its* table, repeating this until delivery.

---

## 🖱️ Controls & Keyboard/Mouse Interactions

| Action | Control / Interaction |
| :--- | :--- |
| **Move Routers** | Left-click and drag any router node on the canvas grid. |
| **Connect Routers (Canvas)** | Click and drag from the bottom connector handle of one router node and drop it onto another router node. |
| **Connect Routers (Button)** | Click **Connect Routers** in the left sidebar and type the letters of the two routers (e.g. `A` and `B`). |
| **Edit Connection Latency** | **Double-click** any connection edge line, enter a new number in the prompt, and click submit. |
| **Simulate Router Failure** | Click a router node to select it, then click **⚡ Toggle Router Failure** in the sidebar. |
| **Delete Connection** | Click to select any connection edge line (it will highlight), then click **Remove Connection** in the sidebar. |
| **Delete Router** | Click to select any router node, then click **Remove Router** in the sidebar. |
| **Simulate Packet** | Calculate a route, then click **▶ Simulate Packet** on the right panel to watch the hop-by-hop logs compile. |

---

## 📂 Codebase File Map

Here is the directory structure for files in the `src/` folder:

```
src/
├── App.tsx                   # Master dashboard coordinator & layout
├── App.css                   # Layout styling, legend, animations & dark mode elements
├── index.css                 # Global styling reset and baseline HTML setup
├── main.tsx                  # React DOM mounting entry point
├── types.ts                  # Shared TypeScript type definitions
├── utils.ts                  # Grid calculations & unused alphabet letter generators
├── dijkstra.ts               # Core shortest-path mathematical algorithm
├── packetSimulator.ts        # Hop-by-hop packet traversal simulation check
├── hooks/
│   ├── useModal.ts           # Async promise controller for dialog overlays
│   └── useNetwork.ts         # Central network, canvas edges & node state engine
└── components/
    ├── Modal.tsx             # Custom dialog popup box
    ├── NetworkCanvas.tsx     # Wrapper for React Flow viewport viewport controls
    ├── ResultPanel.tsx       # Right side panels containing paths, simulator & routing tables
    ├── RouterNode.tsx        # Styled customized React Flow node with SVGs and status indicators
    └── Sidebar.tsx           # Left control column containing selectors and actions
```

---

## 🚀 Local Development Setup

To run this project locally, ensure you have [Node.js](https://nodejs.org/) installed:

```bash
# 1. Clone the repository
git clone https://github.com/kingsleyweb-tech/networking-routing-simulator.git

# 2. Navigate to the project root directory
cd networking-routing-simulator

# 3. Install NPM dependencies
npm install

# 4. Start the Vite local development server
npm run dev
```

The app will launch at `http://localhost:5173`. Any changes to the source code will hot-reload in real-time.

---

## 🛠️ Build and Deployment

To compile the application into static files ready for deployment to platforms like GitHub Pages, Vercel, Netlify, or AWS S3:

```bash
# Compile and build production bundle
npm run build
```

This generates a optimized output in the `dist/` directory.
