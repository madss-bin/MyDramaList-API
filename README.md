# MyDramaList API

<div align="center">
  <img src="docs/img.png" alt="MDL API Banner" width="100%" />
  <br />
  <br />

  [![Docker](https://img.shields.io/badge/Docker-Enabled-blue?style=for-the-badge&logo=docker)](https://hub.docker.com/)
  [![FastAPI](https://img.shields.io/badge/FastAPI-Powered-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
  [![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python)](https://www.python.org/)

  <h3>The unofficial API for MyDramaList.com</h3>
  
  [Quick Start](#quick-start) • [Features](#features) • [Documentation](docs.md)

</div>

---

## Features

- **Search**: Powerful search for dramas and movies.
- **Details**: Comprehensive metadata including summaries, ratings, and ranks.
- **Cast & Crew**: Full cast lists with role details.
- **Episodes**: Episode guides with images and synopses.
- **Seasonal**: Trending shows by season and year.
- **Fast & Lightweight**: Built with FastAPI for high performance.
- **Docker Ready**: Deploy anywhere with a single container.

## Quick Start

### Local Run

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

### Docker

```bash
docker build -t mdl-api .
docker run -p 8000:8000 mdl-api
```

Visit `http://localhost:8000/api/health` to verify status.

## Documentation

For full API endpoint reference and detailed usage examples, please see [Documentation](docs/docs.md).
