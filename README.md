# Scrap Metal Request Management System

A Django coursework project for managing scrap metal collection requests, pricing and related services.

## Features

- User accounts and roles.
- Request creation, editing and status tracking.
- Scrap categories, item weights and prices.
- Request-level price calculation including additional services.
- Photo uploads, dashboards and model change history.

## Technical overview

Python, Django, SQLite, Django ORM, django-simple-history and HTML templates.

The `met/` application contains domain models, views, forms and migrations. The `web_site/` package contains Django configuration.

## Local development

Use a separate local environment and a fresh database. Install the dependencies in `requirements.txt` and `django-simple-history` (which is imported by the application but currently missing from the dependency list). Django migrations and `manage.py runserver` are the intended local workflow; a clean installation has not yet been verified.

## Project status

Educational prototype. Review development secrets, authentication, existing database contents and uploaded files before deployment or sharing. Do not use real customer data in a demonstration.
