# Skill Recogintion Backend

Skill Recognition is a Machine Learning–based web application developed as part of a **Master’s course: Introduction to Data Science** at the University of Helsinki.

This repository contains the **backend** of the application, built using **Django**, and focuses on skill extraction and analysis from job descriptions.

## Project Goal

The goal of this project is to help users easily identify:

- **Required skills** mentioned in a job description
- **Missing skills** based on predefined or learned skill sets

By automating skill extraction, the system helps job seekers to identify faster and better understand role expectations and skill gaps.

---

## Installaton Guide

### Create and activate virtual environment

```
python -m venv venv

# On macOS/Linux
source venv/bin/activate

# On Windows
venv\Scripts\activate
```

### Install Dependencies

```
pip install -r requirements.txt
```

### Create PostgreSQL Database

Install postgres in your local machine or you can use remote postres database provided by cloud server

### Create .env file and set environment variables

```
ENV_TYPE="DEVELOPMENT"
SECRET_KEY="dja-7jx4nf36$3"

DB_NAME="db_skill"
DB_USER="admin"
DB_PASSWORD="admin"
DB_HOST="localhost"
DB_PORT="5432"

RUNPOD_API_ENDPOINT=""
RUNPOD_API_ACCESS_KEY=""

RAPID_API_KEY=""
```

### Apply database migrations

```
python manage.py migrate
```

### Run the project

```
python manage.py runserver
```
