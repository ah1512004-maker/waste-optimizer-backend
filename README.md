# Waste Optimizer Backend

A prototype for waste-collection route confirmation and vehicle energy simulation. The Flask API maintains simulated vehicle state and provides an energy summary; a browser interface is included.

## Repository contents

The repository contains confirm_server.py (API and simulation), index.html (route confirmation interface), and requirements.txt (Python dependencies).

## Local backend

With Python 3 and pip installed, run these commands from the repository directory:

`python -m pip install -r requirements.txt`

`python confirm_server.py`

The development server listens on port 5000. The /simulate endpoint returns counts and an energy comparison.

## Prototype notes

The model uses an embedded demo distance matrix and parameters. Results are illustrative; review configuration and data before use beyond local experimentation.
