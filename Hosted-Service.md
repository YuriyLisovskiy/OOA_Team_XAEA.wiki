The system is written using two main technologies: [Django REST Framework](https://www.django-rest-framework.org/) (based on [Django](https://www.djangoproject.com/)) and [React](https://reactjs.org/) library.

Additionally, our project depends on:
* `django`
* `django-storages`
* `django-rest-framework`
* `gunicorn`
* `...`

For more dependencies, follow this [link](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/network/dependencies).

All components are hosted using [Google Cloud Platform](https://cloud.google.com/).

Web API and React application are deployed to [Cloud Run](https://cloud.google.com/run) in [Docker](https://www.docker.com/) containers. For the backend part, [Python 3.7](https://www.python.org/downloads/release/python-370/) environment is used and for React application we configured [Nginx](https://nginx.org/) web server in lightweight [Alpine](https://hub.docker.com/_/alpine)-based container.

Also, we used the database instance with a secured connection (signed SSL certificate provided by [Cloud SQL](https://cloud.google.com/sql)). An instance has two users: `postgres` (root) and `web-api` (client for backend application).

Here is a link for visiting our site: [StudArt](https://studart-frontend-oabbs5w3za-uc.a.run.app/artworks).

[< Security Model](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Security-Model) | [Telemetry >](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Telemetry)