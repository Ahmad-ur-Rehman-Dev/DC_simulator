# DC_simulator
DC circuit simulator to check current or other unknown values.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DC Circuit Simulator — Nodal Analysis</title>
  <style>
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      margin: 0;
      padding: 12px;
      background: #f4f6f9;
      color: #1e293b;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    h1 { font-size: 1.25rem; margin: 0 0 10px 0; }
    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      justify-content: center;
      margin-bottom: 10px;
      max-width: 720px;
    }
    button {
      padding: 8px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 6px;
      background: #ffffff;
      color: #0f172a;
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
    }
    button.active {
      background: #2563eb;
      color: #ffffff;
      border-color: #1d4ed8;
    }
    button.run-btn {
      background: #16a34a;
      color: #ffffff;
      border-color: #15803d;
    }
    button.danger-btn {
      background: #fee2e2;
      color: #991b1b;
      border-color: #fecaca;
    }
    .hint {
      font-size: 0.85rem;
      color: #475569;
      margin-bottom: 8px;
      text-align: center;
    }
    canvas {
      background: #ffffff;
      border: 2px solid #94a3b8;
      border-radius: 8px;
      touch-action: none;
      max-width: 100%;
    }
    .panel {
      width: 100%;
      max-width: 720px;
      margin-top: 12px;
      background: #ffffff;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      padding: 12px;
    }
    .panel h2 { font-size: 1rem; margin: 0 0 8px 0; }
    pre {
      margin: 0;
      white-space: pre-wrap;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.9rem;
      line-height: 1.45;
    }
    .error { color: #dc2626; font-weight: 600; }
    .ok { color: #0f172a; }
  </style>
</head>
<body>
  <h1>DC Circuit Simulator (Nodal Analysis)</h1>

  <div class="toolbar" id="toolbar">
    <button data-tool="source" class="active">DC Source (V)</button>
    <button data-tool="resistor">Resistor (Ω)</button>
    <button data-tool="wire">Wire</button>
    <button data-tool="ground">Ground</button>
    <button data-tool="edit">Set Value</button>
    <button data-tool="delete">Delete</button>
    <button id="presetBtn">Load 12V Series</button>
    <button id="clearBtn" class="danger-btn">Clear</button>
    <button id="runBtn" class="run-btn">Run</button>
  </div>

  <div class="hint" id="hintText">
    Tap start grid point, then tap end grid point to place a DC Source (+ at first point, - at second).
  </div>

  <canvas id="canvas" width="700" height="420"></canvas>

  <div class="panel">
    <h2>Simulation Output</h2>
    <pre id="output">Click "Run" to solve the circuit.</pre>
  </div>

  <script>
    const canvas = document.getElementById("canvas");
    const ctx = canvas.getContext("2d");
    const outputEl = document.getElementById("output");
    const hintText = document.getElementById("hintText");

    const GRID = 35; // pixels per grid step
    let currentTool = "source";
    let pendingPoint = null;
    let components = [];
    let nextId = 1;

    const HINTS = {
      source: "Tap start grid point (+), then end grid point (-) to place a DC Voltage Source.",
      resistor: "Tap start grid point, then end grid point to place a Resistor.",
      wire: "Tap start grid point, then end grid point to connect nodes with a Wire.",
      ground: "Tap any grid point to place a Ground reference (0 V).",
      edit: "Tap the midpoint of any DC Source or Resistor to change its value.",
      delete: "Tap near the center of any component to remove it."
    };

    // Toolbar selection
    document.querySelectorAll("#toolbar button[data-tool]").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll("#toolbar button[data-tool]").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        currentTool = btn.dataset.tool;
        pendingPoint = null;
        hintText.textContent = HINTS[currentTool];
        draw();
      });
    });

    document.getElementById("clearBtn").addEventListener("click", () => {
      components = [];
      pendingPoint = null;
      outputEl.className = "ok";
      outputEl.textContent = "Grid cleared.";
      draw();
    });

    document.getElementById("presetBtn").addEventListener("click", () => {
      loadDefaultSeriesCircuit();
      draw();
      solveAndDisplay();
    });

    document.getElementById("runBtn").addEventListener("click", solveAndDisplay);

    // Load default 12V source + two 1000-ohm resistors in series (expected current = 6 mA)
    function loadDefaultSeriesCircuit() {
      nextId = 1;
      components = [
        // 12V Source: (+) at (4,3), (-) at (4,8)
        { id: nextId++, type: "source", x1: 4, y1: 3, x2: 4, y2: 8, value: 12 },
        // Top wire from (4,3) to (8,3)
        { id: nextId++, type: "wire", x1: 4, y1: 3, x2: 8, y2: 3, value: 0 },
        // R1 = 1000 ohms from (8,3) to (13,3)
        { id: nextId++, type: "resistor", x1: 8, y1: 3, x2: 13, y2: 3, value: 1000 },
        // Right wire down from (13,3) to (13,8)
        { id: nextId++, type: "wire", x1: 13, y1: 3, x2: 13, y2: 8, value: 0 },
        // R2 = 1000 ohms from (13,8) to (8,8)
        { id: nextId++, type: "resistor", x1: 13, y1: 8, x2: 8, y2: 8, value: 1000 },
        // Bottom wire from (8,8) to (4,8)
        { id: nextId++, type: "wire", x1: 8, y1: 8, x2: 4, y2: 8, value: 0 },
        // Ground at negative terminal (4,8)
        { id: nextId++, type: "ground", x1: 4, y1: 8, x2: 4, y2: 8, value: 0 }
      ];
      pendingPoint = null;
      outputEl.className = "ok";
      outputEl.textContent = "Loaded 12 V source with R1 = 1000 Ω and R2 = 1000 Ω in series. Click Run.";
    }

    // Convert pointer event to snapped grid coordinates
    function getGridPoint(evt) {
      const rect = canvas.getBoundingClientRect();
      const scaleX = canvas.width / rect.width;
      const scaleY = canvas.height / rect.height;
      const px = (evt.clientX - rect.left) * scaleX;
      const py = (evt.clientY - rect.top) * scaleY;
      return {
        gx: Math.round(px / GRID),
        gy: Math.round(py / GRID)
      };
    }

    // Find component closest to a click (for edit or delete)
    function findNearestComponent(gx, gy) {
      let best = null;
      let minDist = 1.1; // grid units tolerance
      for (const c of components) {
        const mx = (c.x1 + c.x2) / 2;
        const my = (c.y1 + c.y2) / 2;
        const d = Math.hypot(gx - mx, gy - my);
        if (d < minDist) {
          minDist = d;
          best = c;
        }
      }
      return best;
    }

    canvas.addEventListener("pointerdown", (evt) => {
      const pt = getGridPoint(evt);

      if (currentTool === "ground") {
        components.push({ id: nextId++, type: "ground", x1: pt.gx, y1: pt.gy, x2: pt.gx, y2: pt.gy, value: 0 });
        draw();
        return;
      }

      if (currentTool === "delete") {
        const target = findNearestComponent(pt.gx, pt.gy);
        if (target) {
          components = components.filter(c => c.id !== target.id);
          draw();
        }
        return;
      }

      if (currentTool === "edit") {
        const target = findNearestComponent(pt.gx, pt.gy);
        if (target && (target.type === "source" || target.type === "resistor")) {
          const unit = target.type === "source" ? "Volts (V)" : "Ohms (Ω)";
          const raw = prompt(`Enter new value in ${unit}:`, target.value);
          if (raw !== null) {
            const num = parseFloat(raw);
            if (!isNaN(num) && (target.type === "source" || num > 0)) {
              target.value = num;
              draw();
            } else {
              alert("Please enter a valid number (resistors must be > 0 Ω).");
            }
          }
        }
        return;
      }

      // Two-point placement for source, resistor, wire
      if (!pendingPoint) {
        pendingPoint = pt;
        draw();
      } else {
        if (pendingPoint.gx === pt.gx && pendingPoint.gy === pt.gy) {
          pendingPoint = null;
          draw();
          return;
        }
        let defaultVal = 0;
        if (currentTool === "source") defaultVal = 12;
        if (currentTool === "resistor") defaultVal = 1000;

        components.push({
          id: nextId++,
          type: currentTool,
          x1: pendingPoint.gx,
          y1: pendingPoint.gy,
          x2: pt.gx,
          y2: pt.gy,
          value: defaultVal
        });
        pendingPoint = null;
        draw();
      }
    });

    // ==================== DRAWING ====================
    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Draw grid dots
      ctx.fillStyle = "#cbd5e1";
      for (let x = GRID; x < canvas.width; x += GRID) {
        for (let y = GRID; y < canvas.height; y += GRID) {
          ctx.beginPath();
          ctx.arc(x, y, 2, 0, Math.PI * 2);
          ctx.fill();
        }
      }

      // Draw components
      for (const c of components) {
        const x1 = c.x1 * GRID, y1 = c.y1 * GRID;
        const x2 = c.x2 * GRID, y2 = c.y2 * GRID;

        if (c.type === "wire") {
          ctx.strokeStyle = "#0f172a";
          ctx.lineWidth = 2.5;
          ctx.beginPath();
          ctx.moveTo(x1, y1);
          ctx.lineTo(x2, y2);
          ctx.stroke();
        } else if (c.type === "ground") {
          ctx.strokeStyle = "#0f172a";
          ctx.lineWidth = 2.5;
          ctx.beginPath();
          ctx.moveTo(x1, y1);
          ctx.lineTo(x1, y1 + 12);
          ctx.moveTo(x1 - 12, y1 + 12);
          ctx.lineTo(x1 + 12, y1 + 12);
          ctx.moveTo(x1 - 8, y1 + 17);
          ctx.lineTo(x1 + 8, y1 + 17);
          ctx.moveTo(x1 - 4, y1 + 22);
          ctx.lineTo(x1 + 4, y1 + 22);
          ctx.stroke();
        } else if (c.type === "resistor") {
          drawTwoTerminal(x1, y1, x2, y2, "#b45309", `R${c.id}: ${formatResistance(c.value)}`, "resistor");
        } else if (c.type === "source") {
          drawTwoTerminal(x1, y1, x2, y2, "#1d4ed8", `V${c.id}: ${c.value} V`, "source");
        }

        // Terminal dots
        ctx.fillStyle = "#0f172a";
        ctx.beginPath();
        ctx.arc(x1, y1, 3.5, 0, Math.PI * 2);
        ctx.arc(x2, y2, 3.5, 0, Math.PI * 2);
        ctx.fill();
      }

      // Highlight pending start point
      if (pendingPoint) {
        ctx.strokeStyle = "#dc2626";
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.arc(pendingPoint.gx * GRID, pendingPoint.gy * GRID, 7, 0, Math.PI * 2);
        ctx.stroke();
      }
    }

    function drawTwoTerminal(x1, y1, x2, y2, color, label, kind) {
      const dx = x2 - x1;
      const dy = y2 - y1;
      const len = Math.hypot(dx, dy);
      const angle = Math.atan2(dy, dx);

      ctx.save();
      ctx.translate(x1, y1);
      ctx.rotate(angle);

      ctx.strokeStyle = color;
      ctx.lineWidth = 2.5;

      if (kind === "resistor") {
        const bodyLen = Math.min(44, len * 0.6);
        const lead = (len - bodyLen) / 2;
        ctx.beginPath();
        ctx.moveTo(0, 0);
        ctx.lineTo(lead, 0);
        const zig = 6;
        const step = bodyLen / 6;
        for (let i = 0; i < 6; i++) {
          const zx = lead + step * (i + 0.5);
          const zy = (i % 2 === 0) ? -zig : zig;
          ctx.lineTo(zx, zy);
        }
        ctx.lineTo(lead + bodyLen, 0);
        ctx.lineTo(len, 0);
        ctx.stroke();
      } else {
        // Voltage source circle with + near (x1,y1) and - near (x2,y2)
        const r = 15;
        const mid = len / 2;
        ctx.beginPath();
        ctx.moveTo(0, 0);
        ctx.lineTo(mid - r, 0);
        ctx.moveTo(mid + r, 0);
        ctx.lineTo(len, 0);
        ctx.stroke();

        ctx.fillStyle = "#ffffff";
        ctx.beginPath();
        ctx.arc(mid, 0, r, 0, Math.PI * 2);
        ctx.fill();
        ctx.stroke();

        ctx.fillStyle = color;
        ctx.font = "bold 12px sans-serif";
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";
        ctx.fillText("+", mid - 6, 0);
        ctx.fillText("−", mid + 6, 0);
      }

      ctx.restore();

      // Label above midpoint
      const mx = (x1 + x2) / 2;
      const my = (y1 + y2) / 2;
      ctx.fillStyle = color;
      ctx.font = "bold 12px sans-serif";
      ctx.textAlign = "center";
      ctx.fillText(label, mx, my - 16);
    }

    function formatResistance(ohms) {
      if (ohms >= 1000) return (ohms / 1000).toFixed(ohms % 1000 === 0 ? 0 : 2) + " kΩ";
      return ohms + " Ω";
    }

    function formatCurrent(amps) {
      if (Math.abs(amps) < 1) return (amps * 1000).toFixed(2) + " mA";
      return amps.toFixed(4) + " A";
    }

    // ==================== NODAL ANALYSIS SOLVER ====================
    function solveAndDisplay() {
      try {
        const result = solveCircuit(components);
        outputEl.className = "ok";
        let text = "=== NODE VOLTAGES ===\n";
        for (const n of result.nodes) {
          text += `${n.label}: ${n.voltage.toFixed(4)} V\n`;
        }
        text += "\n=== BRANCH CURRENTS ===\n";
        for (const b of result.branches) {
          text += `${b.label}: ${formatCurrent(b.current)}  (from ${b.fromNode} → ${b.toNode})\n`;
        }
        outputEl.textContent = text;
      } catch (err) {
        outputEl.className = "error";
        outputEl.textContent = "Circuit Error: " + err.message;
      }
    }

    function solveCircuit(comps) {
      if (comps.length === 0) {
        throw new Error("The grid is empty. Place components before running.");
      }

      const grounds = comps.filter(c => c.type === "ground");
      if (grounds.length === 0) {
        throw new Error("Missing ground. Place at least one Ground (0 V) reference.");
      }

      const activeComps = comps.filter(c => c.type === "resistor" || c.type === "source");
      if (activeComps.length === 0) {
        throw new Error("No DC sources or resistors found.");
      }

      // Union-Find to merge grid points connected by wires
      const parent = new Map();
      const key = (x, y) => `${x},${y}`;
      function find(k) {
        if (!parent.has(k)) parent.set(k, k);
        if (parent.get(k) !== k) parent.set(k, find(parent.get(k)));
        return parent.get(k);
      }
      function union(a, b) {
        const ra = find(a), rb = find(b);
        if (ra !== rb) parent.set(ra, rb);
      }

      // Register all endpoints
      for (const c of comps) {
        find(key(c.x1, c.y1));
        if (c.type !== "ground") find(key(c.x2, c.y2));
        if (c.type === "wire") union(key(c.x1, c.y1), key(c.x2, c.y2));
      }

      // Merge all ground points into a single ground root
      const groundRoot = find(key(grounds[0].x1, grounds[0].y1));
      for (let i = 1; i < grounds.length; i++) {
        union(groundRoot, find(key(grounds[i].x1, grounds[i].y1)));
      }
      const refRoot = find(groundRoot);

      // Assign integer node IDs (0 = Ground, 1..N = unknown nodes)
      const rootToNode = new Map();
      rootToNode.set(refRoot, 0);
      let nodeCount = 0;

      for (const c of activeComps) {
        for (const pt of [[c.x1, c.y1], [c.x2, c.y2]]) {
          const r = find(key(pt[0], pt[1]));
          if (!rootToNode.has(r)) {
            nodeCount++;
            rootToNode.set(r, nodeCount);
          }
        }
      }

      // Check for floating / disconnected single-terminal nodes
      const degree = new Array(nodeCount + 1).fill(0);
      for (const c of activeComps) {
        const n1 = rootToNode.get(find(key(c.x1, c.y1)));
        const n2 = rootToNode.get(find(key(c.x2, c.y2)));
        if (c.type === "source" && n1 === n2) {
          throw new Error(`Shorted DC source V${c.id}: both terminals are on the same node.`);
        }
        degree[n1]++;
        degree[n2]++;
      }
      for (let n = 1; n <= nodeCount; n++) {
        if (degree[n] < 2) {
          throw new Error(`Floating node detected (Node ${n} has an open/unconnected terminal).`);
        }
      }

      const sources = comps.filter(c => c.type === "source");
      const resistors = comps.filter(c => c.type === "resistor");
      const size = nodeCount + sources.length;

      // Build Modified Nodal Analysis matrix A * x = z
      const A = Array.from({ length: size }, () => new Array(size).fill(0));
      const z = new Array(size).fill(0);

      // Stamp resistors into conductance submatrix G
      for (const r of resistors) {
        const n1 = rootToNode.get(find(key(r.x1, r.y1)));
        const n2 = rootToNode.get(find(key(r.x2, r.y2)));
        if (n1 === n2) continue; // resistor shorted across same node carries 0 A
        const g = 1 / r.value;
        if (n1 > 0) A[n1 - 1][n1 - 1] += g;
        if (n2 > 0) A[n2 - 1][n2 - 1] += g;
        if (n1 > 0 && n2 > 0) {
          A[n1 - 1][n2 - 1] -= g;
          A[n2 - 1][n1 - 1] -= g;
        }
      }

      // Stamp DC voltage sources
      sources.forEach((s, idx) => {
        const nPos = rootToNode.get(find(key(s.x1, s.y1)));
        const nNeg = rootToNode.get(find(key(s.x2, s.y2)));
        const row = nodeCount + idx;
        if (nPos > 0) {
          A[nPos - 1][row] += 1;
          A[row][nPos - 1] += 1;
        }
        if (nNeg > 0) {
          A[nNeg - 1][row] -= 1;
          A[row][nNeg - 1] -= 1;
        }
        z[row] = s.value;
      });

      const sol = gaussianElimination(A, z);

      // Extract node voltages
      const nodeVoltages = new Array(nodeCount + 1).fill(0);
      for (let n = 1; n <= nodeCount; n++) {
        nodeVoltages[n] = sol[n - 1];
      }

      const nodes = [{ id: 0, label: "Node 0 (Ground)", voltage: 0 }];
      for (let n = 1; n <= nodeCount; n++) {
        nodes.push({ id: n, label: `Node ${n}`, voltage: nodeVoltages[n] });
      }

      // Extract branch currents
      const branches = [];
      for (const r of resistors) {
        const n1 = rootToNode.get(find(key(r.x1, r.y1)));
        const n2 = rootToNode.get(find(key(r.x2, r.y2)));
        const current = (nodeVoltages[n1] - nodeVoltages[n2]) / r.value;
        branches.push({
          label: `Resistor R${r.id} (${formatResistance(r.value)})`,
          fromNode: `Node ${n1}`,
          toNode: `Node ${n2}`,
          current
        });
      }

      sources.forEach((s, idx) => {
        const nPos = rootToNode.get(find(key(s.x1, s.y1)));
        const nNeg = rootToNode.get(find(key(s.x2, s.y2)));
        // MNA current variable is current entering (+) terminal; conventional load current leaves (+)
        const currentDelivered = -sol[nodeCount + idx];
        branches.push({
          label: `DC Source V${s.id} (${s.value} V)`,
          fromNode: `Node ${nPos} (+)`,
          toNode: `Node ${nNeg} (−) [external]`,
          current: currentDelivered
        });
      });

      return { nodes, branches };
    }

    function gaussianElimination(A, z) {
      const n = z.length;
      const M = A.map((row, i) => [...row, z[i]]);

      for (let col = 0; col < n; col++) {
        // Partial pivoting
        let maxRow = col;
        for (let r = col + 1; r < n; r++) {
          if (Math.abs(M[r][col]) > Math.abs(M[maxRow][col])) maxRow = r;
        }
        [M[col], M[maxRow]] = [M[maxRow], M[col]];

        if (Math.abs(M[col][col]) < 1e-12) {
          throw new Error("Singular circuit matrix (check for shorted voltage sources or floating subcircuits).");
        }

        for (let r = col + 1; r < n; r++) {
          const factor = M[r][col] / M[col][col];
          for (let c = col; c <= n; c++) {
            M[r][c] -= factor * M[col][c];
          }
        }
      }

      const x = new Array(n).fill(0);
      for (let i = n - 1; i >= 0; i--) {
        let sum = M[i][n];
        for (let j = i + 1; j < n; j++) {
          sum -= M[i][j] * x[j];
        }
        x[i] = sum / M[i][i];
      }
      return x;
    }

    // Initialize with the 12V + two 1kΩ series test circuit
    loadDefaultSeriesCircuit();
    draw();
  </script>
</body>
</html>
