# Python, Vue and PostgreSQL ToDo App


## Python
https://www.python.org/

### Setup

```
py -3 -m venv .venv
.venv\Scripts\activate
pip install Flask
```

### Run

`python -m flask -A server run`

### Run with Docker

```
docker build -t python-vue-postgres-todo .
docker run --rm -p 5000:5000 python-vue-postgres-todo
```

The server is available at http://localhost:5000.


### Flask (REST API)
https://flask.palletsprojects.com/en/2.0.x/

## Vue
https://vuejs.org/

## PostgreSQL
https://www.postgresql.org/
