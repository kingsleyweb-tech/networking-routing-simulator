# 🌐 Network Routing Simulator

An interactive, visual network simulation application. It models how computers, routers, and servers communicate across the Internet using **Dijkstra's Algorithm** to calculate paths with the lowest latency. 

Built with **React**, **TypeScript**, **React Flow**, and custom **Vanilla CSS**.

---

## 📖 The Core Concepts (Explained Simply)

If you are new to networking, here is how the simulator works behind the scenes:

### 1. The Network Layout
*   **Routers (Nodes):** Think of these as cities or post offices. They receive packets of data and forward them to the next destination.
*   **Connections (Edges):** Think of these as highways connecting the cities.
*   **Latency (Weight):** The time it takes (in milliseconds - `ms`) for data to travel along a highway. A lower latency means a faster connection.

---

### 2. How Dijkstra's Algorithm Works
Dijkstra's algorithm is like a smart GPS navigation system. 
Suppose you want to send data from **Router A** to **Router F**:
1. Dijkstra starts at **A** and looks at all adjacent connections.
2. It keeps track of the shortest travel time to every router it discovers.
3. It always explores the fastest route first.
4. Even if there is a direct highway `A → F` that takes **100 ms**, Dijkstra might find that taking `A → B → E → F` only takes **63 ms** in total. It will choose the **63 ms** route because it is faster!

---

### 3. What is a Routing Table and Next Hop?
In the real world, a router doesn't know the entire path to the final destination. Instead, it uses a **Routing Table**. 

Think of a routing table as a signpost at a highway junction. For every possible destination router, it tells the router:
1. **Minimum Latency:** The fastest time it will take to get there.
2. **Next Hop:** The next immediate router to send the data to.

**Example Routing Table for Router A:**
*   If destination is **C**, Next Hop is **B** (because the path is `A → B → C`).
*   Router A just hands the packet to **B** and says, *"You take it from here."*

---

### 4. Router Failures & Packet Simulation
*   **Router Failure:** Click on a router and click **Toggle Router Failure** to make it go offline (red). When a router goes offline, it can no longer send or receive data.
*   **Dijkstra Recalculation:** If you calculate a path and a router is offline, Dijkstra automatically finds a detour path around the broken router.
*   **Packet Simulation:** Clicking **Simulate Packet** sends a digital packet step-by-step along the route. If a router goes DOWN mid-simulation or was already down, you will see a detailed log of where the packet was lost.

---

## 📂 File Directory & Explanation

Here is what every file in the `src/` folder does in plain English:

### ⚙️ Main & Utilities
*   **`src/main.tsx`:** The starting gate of the app. It mounts the React application onto the webpage.
*   **`src/types.ts`:** Holds basic dictionary definitions (TypeScript types) for things like Router Status (`up` or `down`).
*   **`src/utils.ts`:** Contains helper math. It calculates where to place new routers on the screen so they don't spawn on top of each other, and finds the next unused letter (A, B, C, etc.) when you create a new router.

### 🧠 Logic Engines
*   **`src/dijkstra.ts`:** The algorithm brain. It takes all your active routers and connections, runs Dijkstra's algorithm, and returns the best path, total latency, and the complete routing table.
*   **`src/packetSimulator.ts`:** The simulator engine. It walks through a path hop-by-hop, checking if each router is active (`up`) or failed (`down`), and returns a list of logs showing where the packet succeeded or failed.

### 🎣 Custom Hooks (State Controllers)
*   **`src/hooks/useModal.ts`:** Controls the custom dialog modals. Instead of using ugly browser alerts, it allows the app to wait for you to type latency values or click confirm buttons.
*   **`src/hooks/useNetwork.ts`:** The main state controller. It holds the lists of routers, connections, paths, and handles adding/removing connections or toggling router failures.

### 🎨 Visual Components
*   **`src/App.tsx`:** The master controller. It puts the Sidebar, Canvas, Result Panel, and Modals together into the 3-column dashboard layout.
*   **`src/components/Sidebar.tsx`:** The left panel. Contains the buttons to add/remove routers, and the form to select source/destination routers.
*   **`src/components/NetworkCanvas.tsx`:** The middle panel. Renders the interactive grid canvas where you can drag routers, see connections, and zoom/pan.
*   **`src/components/ResultPanel.tsx`:** The right panel. Displays the calculated best route path, the routing table, and the interactive **Packet Simulation** log with animations.
*   **`src/components/Modal.tsx`:** The custom alert popup window. Used for error popups, connection confirmation prompts, and latency input boxes.
*   **`src/App.css` & `src/index.css`:** The stylesheets that define the layout colors (sleek dark mode controls, clean borders, spacing, animations, and typography).

---

## 🚀 How to Run locally

Follow these simple commands to run the simulator on your computer:

```bash
# 1. Install dependencies
npm install

# 2. Start the local server
npm run dev
```

Open `http://localhost:5173` in your web browser to play with the simulator!
