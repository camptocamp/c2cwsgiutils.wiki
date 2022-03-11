No more use the Docker image as base image in your project but use the [pypi package with standard extra `c2cwsgiutils[standard]`](https://pypi.org/project/c2cwsgiutils/).

That's imply that you can choose the base image that's you need, (e.g. [osgeo/gdal](https://hub.docker.com/r/osgeo/gdal) :-) )

But that also imply that's you need to update your project configuration files.

We provide an [example application](https://github.com/camptocamp/c2cwsgiutils/tree/5.0/acceptance_tests/app) (that's tested in the CI)

Then c2cwsgiutils we bust by a Pyramid extension that we use it with the [include me](https://github.com/camptocamp/c2cwsgiutils/blob/5.0/acceptance_tests/app/c2cwsgiutils_app/__init__.py#L36).

