# DC Circuit Simulator (Nodal Analysis)

A lightweight, browser-based interactive DC circuit builder and solver built with vanilla HTML5 Canvas and JavaScript. It uses **Modified Nodal Analysis (MNA)** and Gaussian elimination to calculate node voltages and branch currents in real time—with zero external dependencies.

## Features

- **Interactive Grid Schematic Editor:** Snap-to-grid canvas supporting mouse and touch input.
- **Core DC Components:** Place DC Voltage Sources (`V`), Resistors (`Ω`), Wires, and Ground (`0 V`) references.
- **In-Place Editing:** Modify voltage and resistance values or delete components directly on the canvas.
- **Built-in Preset:** Includes a pre-configured `12 V` series circuit (`R1 = 1 kΩ`, `R2 = 1 kΩ`) for instant testing.
- **Modified Nodal Analysis Solver:** Automatically merges wire-connected nodes using a Union-Find algorithm, detects floating or shorted circuits, and computes exact node voltages and branch currents.
- **Zero Dependencies:** Contained entirely within a single HTML file—no build tools, servers, or libraries required.

## Getting Started

### Prerequisites
Any modern web browser (Chrome, Firefox, Safari, Edge).

### Running the Simulator
1. Clone or download this repository:
   ```bash
   git clone https://github.com
   ```
2. Navigate to the project folder:
   ```bash
   cd dc-circuit-simulator
   ```
3. Open `index.html` directly in your web browser (double-click the file or drag it into a browser window).

## How to Use

1. **Select a Tool:** Choose **DC Source (V)**, **Resistor (Ω)**, **Wire**, or **Ground** from the top toolbar.
2. **Place Components:**
   - For **Sources, Resistors, and Wires**: Click/tap a starting grid dot, then click/tap an ending grid dot. *(Note: For DC Sources, the first point is `+` and the second point is `−`.)*
   - For **Ground**: Click/tap any single grid dot to assign a `0 V` reference node.
3. **Edit or Delete:**
   - Select **Set Value** and click the center of any source or resistor to update its value.
   - Select **Delete** and click near the center of a component to remove it.
4. **Simulate:** Click the green **Run** button to view calculated **Node Voltages** and **Branch Currents** in the output panel below the canvas.

## How It Works

1. **Node Identification:** Uses a Disjoint-Set (Union-Find) data structure to group grid coordinates connected by ideal wires and assigns `Node 0` to all Ground symbols.
2. **Circuit Validation:** Checks for a valid ground reference, floating/open terminals, and shorted voltage sources before solving.
3. **Matrix Formulation & Solving:** Constructs the conductance and incidence matrix ($A \cdot x = z$) using Modified Nodal Analysis and solves the linear system via Gaussian elimination with partial pivoting.

## License

This project is licensed under the [MIT License](LICENSE).
