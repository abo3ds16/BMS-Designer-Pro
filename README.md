<p align="center">
  <img src="https://img.shields.io/badge/BMS-Designer%20Pro-1a73e8?style=for-the-badge&labelColor=0f172a&logo=blueprint&logoColor=white" alt="BMS Designer Pro"/>
</p>

<h1 align="center">🏢 BMS Designer Pro</h1>

<p align="center">
  <b>A full-stack, browser-based CAD tool for designing Building Management System (BMS) control schematics — from drag-and-drop wiring diagrams to automated invoices and point lists.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Excel-Database-217346?style=flat-square&logo=microsoft-excel&logoColor=white" />
  <img src="https://img.shields.io/badge/PDF-Export-FF0000?style=flat-square&logo=adobe-acrobat-reader&logoColor=white" />
</p>

---

## 📖 What Is BMS Designer Pro?

**BMS Designer Pro** is a professional-grade, web-based schematic design application purpose-built for **HVAC Building Management Systems**. It allows engineers to:

- **Visually design** control diagrams by dragging and dropping real BMS components (sensors, valves, fans, coils, pumps, DDC controllers, etc.) onto an infinite canvas.
- **Automatically generate** professional PDF drawings with title blocks, BOM tables, revision info, and company branding.
- **Export financial documents** — project invoices, material lists, and consolidated BOMs — directly to formatted Excel spreadsheets.
- **Export I/O point lists** that summarize all analog/digital inputs and outputs per system zone, per page, and per project.
- **Manage multiple projects** simultaneously with tabbed workspaces, multi-page support, user authentication, and admin activity tracking.

This tool was built to replace the manual, error-prone workflow of designing BMS control schematics in generic CAD software and then hand-building point lists and invoices in separate Excel files. **BMS Designer Pro unifies the entire workflow into a single application.**

---

## ✨ Key Features

### 🎨 Visual Schematic Designer (Infinite Canvas)
- **Drag-and-drop** placement of 40+ custom SVG component shapes (fans, chillers, cooling towers, pumps, dampers, filters, coils, valves, sensors, BTU meters, thermostats, and more).
- **Drawing tools** — freehand lines, dashed lines, thick piping lines, and rectangles drawn directly on the canvas.
- **System zones** — resizable, named regions that logically group components into HVAC systems (e.g., "AHU-01", "FCU-LOBBY"). System zones support **multipliers** (e.g., x4 means 4 identical systems).
- **DDC controller tables** — visual I/O wiring tables (DI/DO/AI/AO/SW rows) placed on the canvas with **auto-wiring**: dashed lines automatically connect components to their DDC points.
- **Smart snapping** — components snap to edges, corners, and midpoints of pipes, lines, and other structures for precise alignment.
- **Zoom & pan** — Ctrl+Scroll to zoom, Space+Drag or Middle-Click to pan. Full infinite canvas navigation.
- **Multi-select & group operations** — box selection, Shift+Click multi-select, group move, group resize.
- **Copy/Paste** — full clipboard support (Ctrl+C / Ctrl+V) with intelligent ID remapping and parent-child relationship preservation.
- **Undo** — multi-level undo (Ctrl+Z) with up to 10 history states.
- **Arrow key nudging** — move selected items with arrow keys (5px default, 1px with Shift, 20px with Ctrl).
- **Text annotations** — place and style text notes with adjustable font size and rotation.
- **AHU structures** — specialized dual-duct Air Handling Unit structures that components can be dropped into, auto-sizing to fit the duct height.

### 📄 Professional PDF Export
- **Area capture** — select a rectangular region of the canvas, or click directly on a system zone, to capture it as a professional PDF drawing.
- **Auto-generated title block** includes:
  - Company branding (Honeywell / SAMA)
  - Project name, location, drawing number, revision
  - Drawn/Designed/Checked fields with dates
  - System name and "SCHEMATIC CONTROL DIAGRAM" label
  - Scale indicator
- **Bill of Materials (BOM) table** — automatically populated from the captured area's components, showing QTY, Part No., and Description. Editable before export.
- **Notes section** with numbered triangle markers.
- **Dynamic font scaling** — BOM table font auto-shrinks for drawings with 30+ components to fit everything on one page.
- **Wiring lines** are faithfully reproduced in the PDF output with dashed styling.

### 📊 Excel Export Suite
Four distinct Excel export formats, all generated client-side with **ExcelJS**:

| Export Type | Description |
|---|---|
| **Project Invoice** | Full pricing schedule with per-system breakdowns, DDC controller costs, VAT calculation, and grand total. Supports a price multiplier (currency conversion). |
| **Material List** | Same as invoice but without pricing columns — suitable for procurement. |
| **Consolidated Material List** | Aggregates all components across all pages into a single de-duplicated list with total quantities and costs. |
| **I/O Point List** | Server-side generated Excel showing DDC controller I/O capacity, per-system component I/O points, total system points, spare percentage, and DDC station capacity — per page. |

### 📋 I/O Point Report (Per-System)
- Click on any system zone in **I/O Mode** to generate an instant on-screen report.
- Shows every component in the zone with its AI/AO/DI/DO point counts.
- Displays system totals and allows one-click PDF download of the I/O report.

### 🗂️ Multi-Project Workspace
- **Tabbed interface** — open multiple projects simultaneously and switch between them.
- **Multi-page support** — each project can have unlimited pages (panels), renamable and reorderable via drag-and-drop.
- **New / Open / Save** workflow:
  - Create new projects from scratch.
  - Open existing `.html` project files from disk (via File System Access API) or from the server database.
  - **Save to Current** — overwrite the existing file (locally or on server).
  - **Save to New Revision** — "Save As" to a new location using the native OS file picker.

### 🔐 User Authentication & Admin Dashboard
- **Login system** backed by an Excel-based user database (`bms_data.xlsx → Users sheet`).
- **Role-based access** — supports admin and standard user roles.
- **Admin activity dashboard** — shows which users are online, what project they have open, and their last saved revision.
- **Activity logging** — every open, save, and close event is timestamped and written to the Excel database's `Activity` sheet.
- **Auto-save warning** — alerts the user if they haven't saved in a configurable time period.

### 🔧 Component & Controller Database
- All components and DDC controllers are stored in `database/bms_data.xlsx`.
- **Components sheet** — name, model number, price, I/O points (AI/AO/DI/DO) per component.
- **Controllers sheet** — model, I/O limits (AI/AO/DI/DO), price, catalog number.
- **Live sync** — component data is fetched from the server on login and used to resolve prices, models, and I/O points throughout the application.
- **Sidebar catalog** — searchable component list with live filtering.

### 🕹️ DDC Controller Panel
- A floating, draggable, resizable panel that shows available DDC controllers.
- **Toggle controllers on/off** per page — selected controllers are included in exports.
- **Quantity adjustment** — increase/decrease the number of each controller model.
- **I/O override** — swap AI ↔ DI points to match real-world wiring (some controllers allow channel reassignment).
- **Live I/O summary** — shows total capacity vs. total used points for the active page.

---

## 🏗️ Architecture

```
BMS-Designer-Pro/
├── client/                    # React Frontend (Vite)
│   ├── src/
│   │   ├── App.jsx            # Router (Login → Designer)
│   │   ├── pages/
│   │   │   ├── Login.jsx      # Authentication page
│   │   │   └── Designer.jsx   # Core application (~10,400 lines)
│   │   └── index.css          # Global styles
│   ├── package.json           # React 19, Axios, ExcelJS, html2pdf.js, Lucide React
│   └── vite.config.js         # Vite 7 configuration
│
├── server/                    # Node.js Backend (Express)
│   ├── server.js              # REST API (auth, CRUD, file browsing, activity logging)
│   ├── generatePointList.js   # Server-side I/O Point List Excel generator
│   └── package.json           # Express, CORS, XLSX, ExcelJS
│
├── database/
│   └── bms_data.xlsx          # Component catalog, controllers, users, activity log
│
└── Start_Project.bat          # One-click launcher (installs deps + starts both servers)
```

### Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | React 19 + Vite 7 | SPA with infinite canvas designer |
| **UI Icons** | Lucide React | Clean, consistent iconography |
| **PDF Generation** | html2pdf.js | Client-side PDF capture and export |
| **Excel Generation** | ExcelJS (client + server) | Invoice, material list, and point list exports |
| **Backend** | Node.js + Express | REST API, file I/O, authentication |
| **Database** | Excel (bms_data.xlsx via XLSX lib) | Zero-config persistent storage |
| **File Format** | HTML with embedded JSON | Self-describing project files |

### Project File Format
Projects are saved as `.html` files with an embedded `<script id="bms-project-data" type="application/json">` tag containing the full project state (pages, components, positions, zones, controllers). When opened in a browser, the HTML file displays a branded card with a link to launch the designer. When opened in BMS Designer Pro, the embedded JSON is extracted and loaded.

---

## 🚀 Getting Started

### Prerequisites
- **Node.js** (v18 or later recommended)
- A modern web browser (Chrome/Edge recommended for File System Access API support)

### Option 1: One-Click Launch (Windows)
```
Double-click Start_Project.bat
```
The script will:
1. Check for Node.js installation
2. Auto-install dependencies (`npm install`) on first run
3. Start the backend server on port **5000**
4. Start the frontend dev server on port **5173**
5. Open the app in your default browser

### Option 2: Manual Setup
```bash
# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install

# Start backend (Terminal 1)
cd server
node server.js

# Start frontend (Terminal 2)
cd client
npm run dev
```

### Default Access
- **Frontend**: `http://localhost:5173`
- **Backend API**: `http://localhost:5000`
- **Default credentials**: Stored in `database/bms_data.xlsx → Users sheet`

---

## 🖥️ Component Library

BMS Designer Pro includes **40+ custom SVG shapes** organized by category:

| Category | Components |
|---|---|
| **Fans** | Supply Fan (Right), Supply Fan (Left) |
| **Coils** | Cooling Coil, Heating Coil, Cooling Coil w/ Piping, Heating Coil w/ Piping, 3-Way Valve Coils |
| **Valves** | Butterfly Valve (BFV), Motorized Butterfly Valve (MBFV-1/2), Motor Valve (MV), Motor Damper (MD) |
| **Sensors** | Temperature (Hex-Temp), Humidity (Hex-Humid), Temp+Humidity (Hex-TH), Pressure (Hex-P), Flow (Hex-F), DPS, CO Sensor |
| **Equipment** | Chiller, Cooling Tower, BTU Meter, Tank, Thermostat, DX Unit, E-Heater |
| **Dampers** | Vertical Damper, Horizontal Damper |
| **Pumps** | Pump (Up/Down/Left/Right) |
| **Structures** | Thick Line (piping), Free Line, Free Dashed Line, Rectangle, AHU Frames (Hex shapes) |
| **Electrical** | VSD Arrow (Left/Right), Humidifier |
| **DDC** | DDC Table (5-row I/O wiring table), MCC Frame |
| **Annotations** | Text Notes, Triangle Notes (numbered), Triangle Circles/Rectangles |
| **Frames** | Decorative page frames (chevron shapes) |

Each component carries metadata from the Excel database: **name, model number, price, and I/O point requirements (AI/AO/DI/DO)**.

---

## 🔑 Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + S` | Save project |
| `Ctrl + Z` | Undo (up to 10 levels) |
| `Ctrl + C` | Copy selected items |
| `Ctrl + V` | Paste from clipboard |
| `Delete / Backspace` | Delete selected items |
| `Ctrl + Scroll` | Zoom in/out |
| `Ctrl + 0` | Reset zoom to 100% |
| `Ctrl + +/-` | Zoom in/out (keyboard) |
| `Space + Drag` | Pan canvas |
| `Middle Mouse + Drag` | Pan canvas |
| `Arrow Keys` | Move selected (5px) |
| `Shift + Arrow` | Move selected (1px precision) |
| `Ctrl + Arrow` | Move selected (20px fast) |
| `Escape` | Cancel current action / deselect |

---

## 📜 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/data` | Fetch all sheets from Excel database |
| `POST` | `/api/login` | Authenticate user credentials |
| `GET` | `/api/projects/load?path=` | Load a project file (JSON or HTML) |
| `POST` | `/api/projects/save` | Save a project (creates HTML file) |
| `POST` | `/api/projects/export/point-list` | Generate I/O Point List Excel |
| `POST` | `/api/admin/log-activity` | Log user activity (open/save/close) |
| `GET` | `/api/admin/activity` | Get all user activity (admin) |
| `GET` | `/api/browse-folders?path=` | Browse server filesystem folders |

---

## 👨‍💻 About

**BMS Designer Pro** was built as an internal productivity tool for BMS/HVAC engineering teams to streamline the entire workflow from schematic design to project costing. It replaces fragmented workflows across AutoCAD, Excel, and manual documentation with a unified, browser-based experience.

**Built for Sama Automation** — Honeywell Partener, Cairo, Egypt.
