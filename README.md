# url-shortener

Encurtador de URLs simples e leve escrito em Go, com armazenamento em Redis e API REST.

Permite encurtar URLs longas, redirecionar para a URL original através do código curto e consultar métricas dos domínios mais encurtados.

## Funcionalidades

- 🔗 Encurtar URLs (`POST /shorten`)
- ➡️ Redirecionar para a URL original (`GET /{shortURL}`)
- 📊 Consultar os 3 domínios mais encurtados (`GET /metrics`)
- 💾 Armazenamento em Redis
- 🐳 Suporte a Docker e Docker Compose
- 🧪 Código organizado por camadas (handlers, models, router, storage)

## API

### Encurtar uma URL

**POST** `/shorten`

**Corpo da requisição:**
```json
{
  "url": "https://exemplo.com/algum/caminho/muito/longo"
}
```

**Resposta de sucesso (200):**
```json
{
  "short_url": "http://localhost:8080/abc123"
}
```

**Resposta de erro:**
- `400 Bad Request` — corpo inválido
- `503 Service Unavailable` — Redis offline
- `500 Internal Server Error` — erro ao salvar

### Redirecionar para a URL original

**GET** `/{shortURL}`

Exemplo: `GET /abc123`

Redireciona (301 Moved Permanently) para a URL original armazenada.

**Resposta de erro:**
- `404 Not Found` — short URL não encontrada
- `503 Service Unavailable` — Redis offline

### Métricas de domínios

**GET** `/metrics`

Retorna os 3 domínios com mais URLs encurtadas.

**Resposta (200):**
```json
{
  "exemplo.com": 10,
  "google.com": 7,
  "github.com": 5
}
```

## Pré-requisitos

- Go 1.22+
- Redis (local ou remoto)
- Docker e Docker Compose (opcional, para rodar em contêiner)

## Executando localmente

### Com Docker Compose (recomendado)

Sobe a aplicação e o Redis juntos:

```bash
docker-compose up --build
```

A aplicação ficará disponível em `http://localhost:8080` e o Redis em `localhost:6379`.

### Com Go diretamente

1. Certifique-se de que um Redis esteja rodando em `localhost:6379`.
2. Instale as dependências:

```bash
go mod download
```

3. Execute:

```bash
go run main.go
```

A aplicação escutará na porta `8080`.

## Variáveis de ambiente

Atualmente o endereço do Redis é configurado no código (`storage/redis-store.go`):

- Produção/Docker: `redis:6379`
- Testes locais: `localhost:6379` (banco de teste `DB 1`)

Para tornar configurável via variável de ambiente, você pode ajustar `NewRedisStore` para ler `REDIS_ADDR` com `os.Getenv`.

## Estrutura do projeto

```
url-shortener/
├── main.go                 # Ponto de entrada da aplicação
├── go.mod                  # Dependências do módulo Go
├── go.sum                  # Checksums das dependências
├── Dockerfile              # Imagem da aplicação (multi-stage)
├── docker-compose.yml      # Orquestração app + Redis
├── README.md               # Este arquivo
├── handlers/               # Handlers HTTP
│   └── handlers.go
├── models/                 # Modelos de dados
│   └── url.go
├── router/                 # Definição de rotas
│   └── router.go
└── storage/                # Camada de armazenamento (Redis)
    └── redis-store.go
```

### Endpoints

| Método | Caminho          | Descrição               |
|--------|------------------|-------------------------|
| POST   | `/shorten`       | Encurta uma URL         |
| GET    | `/{shortURL}`    | Redireciona para original |
| GET    | `/metrics`       | Top 3 domínios          |

## Tecnologias

- [Go](https://go.dev/) 1.22
- [gorilla/mux](https://github.com/gorilla/mux) — roteador HTTP
- [go-redis/redis/v8](https://github.com/redis/go-redis) — cliente Redis
- Docker / Alpine Linux — imagens de contêiner

## Contribuição

1. Faça um fork do repositório.
2. Crie uma branch: `git checkout -b minha-feature`.
3. Faça suas alterações e commit: `git commit -m 'feat: descrição'`.
4. Envie: `git push origin minha-feature`.
5. Abra um Pull Request.

## Licença

Este projeto está sob a licença MIT.
