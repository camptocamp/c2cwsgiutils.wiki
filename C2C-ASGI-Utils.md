Create a similar utility package for ASGI/Fast API.

## Goal

Don't crate a full equivalent of c2cwsgiutils, but concentrate on points that add the most added-values.

Uses only configuration with environment variable.

## Stack

* [FastAPI](https://github.com/fastapi/fastapi) 
* [UV Corn](https://www.uvicorn.org/) 
* [Health checks](https://pypi.org/project/fastapi-healthchecks/) 
* [Prometheus FastAPI Instrumentator](https://github.com/trallnag/prometheus-fastapi-instrumentator) (possibly only in the example application)
* [Redis](https://redis.readthedocs.io/en/stable/examples/asyncio_examples.html)

## Wanted features

* Health checks 
  * Alembic version
  * Application version

* Admin interface (/c2c)
  * Healschecks
  * Get versions (V)
  * Debug: Thrad stack strace
  * HTTP headers (V)
  * Server times
  * HTTP error
  * Logging (V)
  * Authentication (V)

* [Broadcast](https://github.com/camptocamp/c2cwsgiutils/blob/master/c2cwsgiutils/broadcast/__init__.py) (V)
* Prometheus integration (V)
* [GitHub authentication](https://github.com/camptocamp/c2cwsgiutils/blob/master/c2cwsgiutils/auth.py) (V)

## Example app

Instantiate full feature + Sentry + SqlAlchemy + Prometheus metrics server.