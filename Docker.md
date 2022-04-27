## Instalação 

## Arquivos Docker

### Dockerfile - Python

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

### docker-compose.yml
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

### Start/Up
- docker-compose up -d (-d Libera o cursor) - Start via docker-compose.yml
- docker start ID (ID pode ser os 4 primeiros) - Start somente o container referente ao ID 

### Listar
- docker container ls/ps -a (-a mostra todos executando ou não!)
- docker ps -a 
- docker-compose ps -a

### Stop/Down
- docker-compose down (Paralisa e remove todos os container/rede/imagens/volumes)
- docker stop ID (ID pode ser os 4 primeiros) - Stop somente o container referente ao ID 

### Informações
- docker info - Informações gerais de todos os containers
- docker stats - Informações exatas refererente a memória, CPU e outros

### Deletar
- docker rmi $(docker images -q) - Deletar imagens
- docker rm $(docker ps -a -f status=exited -q) - Deletar uma lista

