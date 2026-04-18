# Installation

## Python Package — `flask-route-bridge`

The Flask integration for route-bridge is now available globally via PyPI. No manual repo download required.

### Install via pip

```bash
pip install flask-route-bridge
```

📦 PyPI: [flask-route-bridge](https://pypi.org/project/flask-route-bridge/0.1.0/)

---

### Requirements

- Python ≥ 3.9
- Flask ≥ 2.3.0

---

### Quick Start

```python
from flask import Flask
from flask_route_bridge import RouteBridge

app = Flask(__name__)
bridge = RouteBridge(app)

@bridge.route("/users", methods=["GET"])
def get_users():
    return {"users": []}
```

## Node Package — [create-route-bridge-app](https://www.npmjs.com/package/create-route-bridge-app)

Scaffold a full route-bridge project (Flask or Express + Next.js frontend) in seconds.

### Install via npm

```bash
npx create-route-bridge-app
```

📦 npm: [create-route-bridge-app](https://www.npmjs.com/package/create-route-bridge-app)

---

### Requirements

- Node.js ≥ 18
- pnpm ≥ 8 (`npm install -g pnpm`)

---

### What it scaffolds

Prompts you for:
1. Project name
2. Backend: `flask` or `express`
3. Include Next.js frontend: `yes` or `no`

Generates a ready-to-run project with sample routes, manifest generation, and a pre-wired typed frontend client.

---

## Previous Installation (deprecated)

Previously users had to clone the repository and install manually:

```bash
git clone https://github.com/Amaan9136/route-bridge
cd route-bridge/python
pip install -e .
```

This is no longer needed. Use `pip install flask-route-bridge` directly.

---

## Related Links

- 🔗 [[GitHub Repository](https://github.com/Amaan9136/route-bridge)](https://github.com/Amaan9136/route-bridge)
- 📦 [[PyPI - flask-route-bridge](https://pypi.org/project/flask-route-bridge/)](https://pypi.org/project/flask-route-bridge/)
- 📦 [[npm - create-route-bridge-app](https://www.npmjs.com/package/create-route-bridge-app)](https://www.npmjs.com/package/create-route-bridge-app)
- 💡 [[Examples - Flask + Next.js](https://github.com/Amaan9136/route-bridge/tree/main/examples/flask-next)](https://github.com/Amaan9136/route-bridge/tree/main/examples/flask-next)
- 💡 [[Examples - Express + Next.js](https://github.com/Amaan9136/route-bridge/tree/main/examples/express-next)](https://github.com/Amaan9136/route-bridge/tree/main/examples/express-next)