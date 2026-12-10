# BB84-Quantum-Key-Distribution
# Quantum Observatory — BB84 Security Lab

React + FastAPI educational website for BB84 quantum key distribution.

## Features
- Statistical BB84 simulation for larger bit counts.
- Actual one-qubit Qiskit Aer circuits for small experiments.
- QBER versus Eve interception sweep with repeated statistical trials and theoretical reference.
- Statistical-model scaling analysis.
- Circuit text diagram and CSV export.

## Project structure

```text
quantum_observatory_bb84/
├── backend/main.py
├── backend/requirements.txt
├── frontend/index.html
├── frontend/package.json
├── frontend/vite.config.js
├── frontend/src/main.jsx
├── frontend/src/App.jsx
├── frontend/src/styles.css
└── colab/Quantum_Observatory_Colab.ipynb
```

## Local run
Python 3.10+ and Node.js 18+ recommended.

Backend terminal:
```bash
cd backend
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Frontend terminal:
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173.

## Google Colab
Upload the project ZIP, extract it, install Python and Node dependencies, start FastAPI on port 8000 and Vite on port 5173, then expose port 5173 through a temporary tunnel. See the supplied Colab notebook.

## Scientific notes
The statistical model is not circuit execution. Qiskit mode executes one-qubit circuits and is limited to 100 bits per API run. For random-basis intercept-resend, ideal expected QBER is approximately p/4 without channel noise. With independent bit-flip noise q, this simplified model expects q + (1-q)p/4. The displayed key length is an educational estimate, not a security proof or guaranteed secret-key rate. This is not a production QKD system and omits authenticated classical communication, full error correction, privacy amplification, and a complete security proof.
