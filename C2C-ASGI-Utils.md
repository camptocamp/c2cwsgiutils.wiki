Create a similar utility package for ASGI/Fast API 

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
  * Get versions
  * Debug Stack strace / HTTP headers
  * Server times
  * HTTP error
  * Logging
  * Authentication

* [Broadcast](https://github.com/camptocamp/c2cwsgiutils/blob/master/c2cwsgiutils/broadcast/__init__.py) 
* Prometheus integration
* [Github authentication](https://github.com/camptocamp/c2cwsgiutils/blob/master/c2cwsgiutils/auth.py) 