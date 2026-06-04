# CalcSphere: High-Performance Computational & Symbolic Matrix Engine 🧮

## Overview
CalcSphere is a planned, high-performance mathematical computing and symbolic algebra engine designed for graduate-level engineering, matrix computations, and graph-theoretic analyses. Utilizing FastAPI, NumPy, and SymPy, this repository provides a computational API and visualization playground for complex systems modeling, matrix operations, and symbolic calculus.

## Problem Statement
Solving complex mathematical models, matrix operations, and graph algorithms often requires specialized desktop software (like MATLAB or Mathematica) that is heavy and lacks web-native execution models. Developers need a lightweight, open-source computational server that can process mathematical symbols and matrices over high-performance REST APIs.

## Solution
CalcSphere addresses this need by providing:
1. **Symbolic Calculus API**: Evaluates derivatives, integrals, and algebraic equations programmatically.
2. **Matrix Solver Pipeline**: Implements row reductions, eigenvalue/eigenvector checks, and singular value decompositions (SVD) using NumPy.
3. **Graph Theory Engine**: Maps nodes and edges to calculate shortest paths and adjacency matrices.

## Features
* **REST Mathematical Server**: Access advanced computing tools over raw JSON.
* **LaTeX Render Engine**: Renders computed equations in high-fidelity LaTeX.
* **Symbolic Equations Solver**: Simplifies multi-variable algebraic models.
* **Matrix Analytics Canvas**: Interactive calculator for matrix inversions and eigen-analysis.

## Architecture
The proposed architecture for the mathematical computing engine:

```mermaid
graph LR
    Client[Next.js LaTeX UI] -->|Post Equations JSON| API[FastAPI Computations Controller]
    API -->|Numerical Matrix Ops| NumPy[NumPy / SciPy Solver]
    API -->|Symbolic Calculus| SymPy[SymPy Algebra Solver]
    API -->|Network Graph Ops| NetX[NetworkX Graph Library]
```

## Technology Stack
* **Backend**: FastAPI (Python), Uvicorn.
* **Mathematical Core**: NumPy, SciPy, SymPy, NetworkX.
* **Frontend UI (Planned)**: Next.js 15, MathJax (LaTeX rendering).

## Installation
### Set Up Server
1. Clone the repository and navigate to the directory:
   ```bash
   git clone https://github.com/eswar1310/calcsphere-math-engine.git
   cd calcsphere-math-engine
   ```
2. Create and activate a Python virtual environment:
   ```bash
   python -m venv venv
   .\venv\Scripts\activate  # Windows
   ```
3. Install dependencies:
   ```bash
   pip install fastapi uvicorn numpy scipy sympy networkx
   ```
4. Run the API:
   ```bash
   uvicorn main:app --reload
   ```

## Usage
Send a POST request to `/api/matrix/eigen` with a matrix array payload to receive the eigenvalues and eigenvectors in structured JSON:
```json
{
  "matrix": [[1, 2], [2, 1]]
}
```

## Results
* **Roadmap Project**: Designed to showcase advanced software engineering, data modeling, and mathematical rigor for admissions committees.

## Screenshots
*(Provide links or placeholders to repository social previews)*
* **Interactive Matrix Analytics Canvas**: `[Insert UI Screenshot]`
* **LaTeX Render Preview**: `[Insert Formula Preview Screenshot]`

## Future Improvements
* Build out a visual graphing playground using Three.js to render 3D surfaces of mathematical functions in real-time.
* Add support for exporting solved steps to PDF/LaTeX formats.

## Project Structure
```text
calcsphere-math-engine/
├── app/
│   ├── api/                   # Matrix, symbolic, and graph solvers
│   ├── main.py                # FastAPI server entrypoint
│   └── config.py              # Computational thresholds
├── requirements.txt           # Math libraries list
└── README.md                  # System roadmap documentation
```

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md) for coding styles.

## License
Distributed under the MIT License. See `LICENSE` for details.

## Contact
Eswar Melam - [LinkedIn](https://linkedin.com/in/eswar-melam) - eswar.melam@gmail.com
