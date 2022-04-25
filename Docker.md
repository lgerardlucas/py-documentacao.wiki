## Instalação 


## Dockerfile - Python

`FROM python:3`

`ENV PYTHONDONTWRITEBYTECODE=1`
`ENV PYTHONUNBUFFERED=1`

`RUN mkdir app \`
    `&& chmod -R 777 /app`

`WORKDIR /app`

`COPY requirements.txt /app/`
`RUN pip install -r requirements.txt`

`RUN useradd -u 1234 pythonuser`
`USER pythonuser`

`COPY . /app/`

## docker-compose.yml
`version: "3.9"`
   
`services:`
  `db:`
    `image: postgres`
    `container_name: postgres13`
    `ports:`
      `- "5432:5432"`
    `volumes:`
      `- ./data/db:/var/lib/postgresql/data`
    `restart: always`
    `environment:`
      `- POSTGRES_DB=postgres`
      `- POSTGRES_USER=postgres`
      `- POSTGRES_PASSWORD=postgres`
      `- POSTGRES_PORT=5432`

  `web:`
    `build: .`
    `command: python manage.py runserver 0.0.0.0:8000`
    `container_name: employee`
    `volumes:`
      `- .:/app`
    `ports:`
      `- "8000:8000"`
    `restart: always`
    `environment:`
      `- POSTGRES_NAME=postgres`
      `- POSTGRES_USER=postgres`
      `- POSTGRES_PASSWORD=postgres`
    `depends_on:`
      `- db`


## Comandos

### Start
- docker-compose up -d (-d Libera o cursor) (Start todos os container via docker-compose)
- docker start ID (ID pode ser os 4 primeiros) 

### Listar
- docker container ls/list/ps -a
- docker-compose ps -a

### Parar
- docker-compose down (Paralisa e remove todos os container/rede/imagens e volumes)
- docker stop ID (ID pode ser os 4 primeiros) 