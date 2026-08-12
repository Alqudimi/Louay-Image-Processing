# Louay Image Processing

A compact Python image-processing application centered on `app.py`. The repository contains the application entry point and a dependency specification in `requirements.txt`.

## Requirements

Python 3.9 or newer is recommended.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run locally

```bash
python app.py
```

Follow the address printed by the application. The exact processing operations and input/output format are defined in `app.py`; review that file before integrating the project into another service.

## Repository layout

| Path | Responsibility |
| --- | --- |
| `app.py` | Application entry point and image-processing workflow |
| `requirements.txt` | Python dependencies |

## Development notes

Add sample inputs and tests before making the application a shared service. Validate file types, image dimensions, output paths, and resource limits when accepting user-uploaded images.
