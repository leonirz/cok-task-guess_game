# Trabalho prático Unidade 1 Docker ---

# ESCOPO (Guess Game — Arquitetura Conteinerizada com Docker Compose) ---

    Infraestrutura conteinerizada para a aplicação **Guess Game** (baseada no repositório original 
    https://github.com/fams/guess_game, orquestrada com **Docker Compose**, utilizando **NGINX** como servidor de arquivos estáticos do frontend React e proxy reverso com balanceamento de carga para múltiplas instâncias do backend **Python (Flask)** conectado a um banco de dados **PostgreSQL** persistente.

    > **Importante:** Nenhum arquivo do código-fonte original da aplicação (`.py`, `.tsx`, `.ts`) foi alterado. 
    Toda a integração de rede, roteamento e variáveis de ambiente foi resolvida exclusivamente na camada de infraestrutura e build dos containers.

---------------------------------------------------------------------------------------------------------------------------------



# ESTRUTURA DE DIRETÓRIOS DO REPOSITÓRIO ---
    .
    ├── frontend/
    │   ├── default.conf          # Configuração do NGINX (SPA + Proxy Reverso + Load Balancer)
    │   ├── Dockerfile            # Multi-stage build (Node 18.17.0 -> NGINX 1.27-alpine)
    │   └── ...                   # Código-fonte original do frontend React
    ├── guess/                    # Código-fonte original das rotas e regras
    ├── repository/               # Código-fonte original dos repositórios de dados (Postgres/SQLite/DynamoDB)
    ├── .env                      # Versões das imagens, tags e variáveis de ambiente
    ├── docker-compose.yml        # Orquestração dos serviços, redes, volumes e réplicas
    ├── Dockerfile                # Build do backend Python 3.12 + Flask
    ├── requirements.txt          # Dependências Python originais
    ├── run.py                    # Ponto de entrada original da aplicação Flask
    └── README.md                 # Documentação da arquitetura e operação

---------------------------------------------------------------------------------------------------------------------------------



# COMO INSTALAR ---
    Como Instalar e Executar
    Pré-requisitos
    Docker e Docker Compose v2 instalados.

    Porta 80 livre no host local.

    Passo a Passo
    Clone este repositório e acesse o diretório do projeto:

    Bash
    git clone [https://github.com/leonirz/cok-task-guess_game.git](https://github.com/leonirz/cok-task-guess_game.git)
    cd cok-task-guess_game
    Construa as imagens e inicie todos os containers em background:

    Bash
    docker compose up -d --build
    Verifique o status dos serviços (4 containers ativos: db, backend-1, backend-2 e nginx):

    Bash
    docker compose ps
    Acesse a aplicação no navegador:

    Abra http://localhost

    Em Maker, cadastre uma palavra/frase secreta e copie o Game ID gerado.

    Em Breaker, informe o Game ID e envie palpites até acertar a senha.

    Comandos Úteis de Verificação e Manutenção
    Comprovar o balanceamento de carga entre as réplicas do backend:

    Bash
    docker compose logs -f backend
    (Ao realizar requisições pelo navegador, os logs exibem as chamadas POST /create e POST /guess/<id> alternando entre backend-1 e backend-2.)

    Encerrar os serviços mantendo os dados persistidos:

    Bash
    docker compose down
    Encerrar os serviços e remover também o volume de dados do PostgreSQL:

    Bash
    docker compose down -v

---------------------------------------------------------------------------------------------------------------------------------



## URL DE ACESSO ---

    Após subir os containers com `docker compose up -d --build`, acesse a aplicação diretamente em:

    - **Aplicação Web (Frontend + Proxy Reverso):** `http://localhost`

---------------------------------------------------------------------------------------------------------------------------------



## Arquitetura e Decisões de Design ---

    1. Serviços Orquestrados
    db (postgres:16-alpine): Banco de dados relacional responsável por armazenar os registros das partidas (game_id, password codificada em Base64 e attempts). Conta com healthcheck via pg_isready para garantir que o banco esteja pronto antes da inicialização do backend.

    backend (guess-game-backend:1.0.0 / Python 3.12-slim): Executa a API REST em Flask (flask run --host=0.0.0.0 --port=5000), escalada horizontalmente em 2 réplicas (deploy.replicas: 2).

    nginx (guess-game-frontend:1.0.0 / Multi-stage Node 18.17.0 + NGINX 1.27-alpine): Compila a aplicação React em tempo de build (npm run build) injetando REACT_APP_BACKEND_URL=/api e copia os artefatos estáticos para uma imagem enxuta do NGINX, que atua simultaneamente como servidor web da SPA e proxy reverso para o cluster de backends.

    2. Isolamento de Redes (networks)
    Foram definidas duas redes bridge isoladas:

    frontend_net: Conecta exclusivamente o container nginx às réplicas do serviço backend.

    backend_net: Conecta exclusivamente as réplicas do serviço backend ao banco de dados db.

    Com essa segmentação, o PostgreSQL fica completamente isolado da camada externa e do proxy reverso, aceitando conexões apenas dos containers da aplicação backend.

    3. Persistência de Dados (volumes)
    O diretório /var/lib/postgresql/data do container db está mapeado para o volume nomeado postgres_data (driver: local).

    Reinicializações, recriações de containers ou atualizações de versão das imagens preservam integralmente os jogos criados no banco de dados.

    4. Balanceamento de Carga e Proxy Reverso (NGINX)
    O NGINX atende na porta 80 e entrega os arquivos estáticos do React na rota / (com fallback try_files $uri $uri/ /index.html para o roteamento SPA).

    Requisições destinadas a /api/* têm o prefixo /api/ removido via rewrite ^/api/(.*)$ /$1 break; antes do encaminhamento, permitindo que as rotas originais do Flask (/create e /guess/<game_id>) operem sem conflito com as rotas de interface do React (/maker e /breaker).

    Para distribuir a carga entre as múltiplas instâncias do serviço backend, o NGINX utiliza o servidor DNS interno do Docker (resolver 127.0.0.11 valid=10s ipv6=off;) combinado com resolução dinâmica via variável (set $backend_upstream http://backend:5000;), garantindo balanceamento Round-Robin ativo entre todas as réplicas.

    5. Resiliência e Alta Disponibilidade
    Reinício Automático: Todos os serviços (db, backend e nginx) utilizam restart: unless-stopped, assegurando recuperação automática em caso de falha de processo ou reinicialização do daemon Docker.

    Ordem de Inicialização Segura: O serviço backend utiliza depends_on com condition: service_healthy vinculado ao db, evitando falhas de conexão na inicialização do Flask.

    Redundância de Aplicação: Com duas réplicas ativas do backend, a indisponibilidade momentânea de uma instância não interrompe o atendimento das requisições.


        ┌────────────────────────────────────┐
        │       Cliente / Navegador          │
        │         http://localhost           │
        └─────────────────┬──────────────────┘
                          │ Porta 80 (HTTP)
                          ▼
        ┌────────────────────────────────────┐
        │         NGINX (1.27-alpine)        │
        │  • Serve build estático do React   │
        │  • Proxy Reverso (/api/* -> /*)    │
        │  • Load Balancer (Round-Robin)     │
        └────────┬──────────────────┬────────┘
                 │  frontend_net    │
    ┌─────────────▼───┐          ┌───▼─────────────┐
    │ backend-1       │          │ backend-2       │
    │ Flask (Py 3.12) │          │ Flask (Py 3.12) │
    └─────────────┬───┘          └───┬─────────────┘
                  │   backend_net    │
                  └────────┬─────────┘
                           ▼
        ┌────────────────────────────────────┐
        │     PostgreSQL (16-alpine)         │
        │   Volume: postgres_data            │
        └────────────────────────────────────┘

---------------------------------------------------------------------------------------------------------------------------------







# ############################################################################################################################
#
# ABAIXO seguem as instruções originais do arquivo README.md vindas do repositório https://github.com/fams/guess_gameLinks 
#
# ############################################################################################################################

# Jogo de Adivinhação com Flask

Este é um simples jogo de adivinhação desenvolvido utilizando o framework Flask. O jogador deve adivinhar uma senha criada aleatoriamente, e o sistema fornecerá feedback sobre o número de letras corretas e suas respectivas posições.

## Funcionalidades

- Criação de um novo jogo com uma senha fornecida pelo usuário.
- Adivinhe a senha e receba feedback se as letras estão corretas e/ou em posições corretas.
- As senhas são armazenadas  utilizando base64.
- As adivinhações incorretas retornam uma mensagem com dicas.
  
## Requisitos

- Python 3.8+ - 3.12
- Flask
- Um banco de dados local (ou um mecanismo de armazenamento configurado em `current_app.db`)
- node 18.17.0

## Instalação

1. Clone o repositório:

   ```bash
   git clone https://github.com/fams/guess_game.git
   cd guess-game
   ```

2. Crie um ambiente virtual e ative-o:

   ```bash
   python3 -m venv venv
   source venv/bin/activate  # Linux/Mac
   venv\Scripts\activate  # Windows
   ```

3. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Configure o banco de dados com as variáveis de ambiente no arquivo start-backend.sh
    1. Para sqlite

        ```bash
            export FLASK_APP="run.py"
            export FLASK_DB_TYPE="sqlite"            # Use SQLITE
            export FLASK_DB_PATH="caminho/db.sqlite" # caminho do banco
        ```

    2. Para Postgres

        ```bash
            export FLASK_APP="run.py"
            export FLASK_DB_TYPE="postgres"       # Use postgres
            export FLASK_DB_USER="postgres"       # Usuário do banco
            export FLASK_DB_NAME="postgres"       # Nome do Banco
            export FLASK_DB_PASSWORD="secretpass" # Senha do banco
            export FLASK_DB_HOST="localhost"      # Hostname
            export FLASK_DB_PORT="5432"           # Porta
        ```

    3. Para DynamoDB

        ```bash
        export FLASK_APP="run.py"
        export FLASK_DB_TYPE="dynamodb"       # Use postgres
        export AWS_DEFAULT_REGION="us-east-1" # AWS region
        export AWS_ACCESS_KEY_ID="FAKEACCESSKEY123456" 
        export AWS_SECRET_ACCESS_KEY="FakeSecretAccessKey987654321"
        export AWS_SESSION_TOKEN="FakeSessionTokenABCDEFGHIJKLMNOPQRSTUVXYZ1234567890"
        ```

5. Execute o backend

   ```bash
   ./start-backend.sh &
   ```

6. Cuidado! verifique se o seu linux está lendo o arquivo .sh com fim de linha do windows CRLF. Para verificar utilize o vim -b start-backend.sh

## Frontend
No diretorio de frontend

1. Instale o node com o nvm. Se não tiver o nvm instalado, siga o [tutorial](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)

    ```bash
    nvm install 18.17.0
    nvm use 18.17.0
    # Habilite o yarn
    corepack enable
    ```

2. Instale as dependências do node com o npm:

    ```bash
    npm install
    ```

3. Exporte a url onde está executando o backend e execute o backend.

   ```bash
    export REACT_APP_BACKEND_URL=http://localhost:5000
    yarn start
   ```

## Como Jogar

### 1. Criar um novo jogo

Acesse a url do frontend http://localhost:3000

Digite uma frase secreta

Envie

Salve o game-id


### 2. Adivinhar a senha

Acesse a url do frontend http://localhost:3000

Vá para o endponint breaker

entre com o game_id que foi gerado pelo Creator

Tente adivinhar

## Estrutura do Código

### Rotas:

- **`/create`**: Cria um novo jogo. Armazena a senha codificada em base64 e retorna um `game_id`.
- **`/guess/<game_id>`**: Permite ao usuário adivinhar a senha. Compara a adivinhação com a senha armazenada e retorna o resultado.

### Classes Importantes:

- **`Guess`**: Classe responsável por gerenciar a lógica de comparação entre a senha e a tentativa do jogador.
- **`WrongAttempt`**: Exceção personalizada que é levantada quando a tentativa está incorreta.



## Melhorias Futuras

- Implementar autenticação de usuário para salvar e carregar jogos.
- Adicionar limite de tentativas.
- Melhorar a interface de feedback para as tentativas de adivinhação.

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).




# Guess Game — Arquitetura Conteinerizada com Docker Compose

Infraestrutura conteinerizada para a aplicação **Guess Game** (baseada no repositório original [`fams/guess_game`](https://github.com/fams/guess_game)), orquestrada com **Docker Compose**, utilizando **NGINX** como servidor de arquivos estáticos do frontend React e proxy reverso com balanceamento de carga para múltiplas instâncias do backend **Python (Flask)** conectado a um banco de dados **PostgreSQL** persistente.

> **Importante:** Nenhum arquivo do código-fonte original da aplicação (`.py`, `.tsx`, `.ts`) foi alterado. Toda a integração de rede, roteamento e variáveis de ambiente foi resolvida exclusivamente na camada de infraestrutura e build dos containers.

---

## URL de Acesso

Após subir os containers com `docker compose up -d --build`, acesse a aplicação diretamente em:

- **Aplicação Web (Frontend + Proxy Reverso):** `http://localhost`

---
