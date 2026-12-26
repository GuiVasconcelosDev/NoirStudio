# NOIR®

E-commerce full-stack composto por API REST em Spring Boot (JWT em cookie `HttpOnly`, CSRF, rate limit e upload de imagens) e frontend estático em HTML, CSS e JavaScript vanilla. Sem gateway de pagamento.

## Stack

**Backend**
- Java 25
- Spring Boot 4.1.0 (`webmvc`, `data-jpa`, `security`, `validation`)
- H2 em memória (`jdbc:h2:mem:lojadb`, console web não incluído)
- JJWT `0.12.6` (`io.jsonwebtoken`)
- Caffeine (cache em memória para rate limiting)
- Lombok
- Maven (`maven-wrapper.properties` configurado para Maven 3.9.16)

**Frontend**
- HTML5, CSS3 e JavaScript vanilla (sem build step)
- `fetch` com `credentials: "include"` e `localStorage` (`noir_cart`)

## Estrutura

```text
NoirStudio/
├── .gitignore
├── .mvn/wrapper/maven-wrapper.properties
├── backend/
│   ├── .env.example
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/noirstudio/loja/
│       │   │   ├── LojaApplication.java
│       │   │   ├── config/
│       │   │   │   ├── DataSeeder.java         # seed de usuário admin e 5 produtos
│       │   │   │   └── WebConfig.java          # serve arquivos de /uploads/**
│       │   │   ├── controller/                 # Auth, Product, Order, Upload
│       │   │   ├── dto/                        # records de request/response
│       │   │   ├── model/                      # AppUser, Category, Order, OrderItem, Product
│       │   │   ├── repository/                 # interfaces Spring Data JPA
│       │   │   ├── security/                   # SecurityConfig, JwtService, JwtAuthFilter, ApiRateLimitFilter, ApplicationConfig
│       │   │   └── service/                    # ProductService, OrderService
│       │   └── resources/application.yaml
│       └── test/java/com/noirstudio/loja/
│           └── LojaApplicationTests.java
└── frontend/
    ├── index.html      # vitrine, filtros por categoria e drawer de carrinho/checkout
    ├── product.html    # detalhe do produto (?id=)
    ├── gallery.html    # galeria em anel 3D controlada por scroll (todos os produtos)
    ├── admin.html      # login, CRUD de produtos com upload e listagem de pedidos
    ├── assets/         # imagens estáticas do seed inicial
    ├── css/            # styles.css, gallery.css
    └── js/             # app.js, product.js, gallery.js, admin.js, scroll-fx.js
```

## Configuração

`application.yaml` carrega variáveis de ambiente e importa `backend/.env` como arquivo `.properties` opcional (`optional:file:.env[.properties]`). A aplicação não sobe sem `APP_JWT_SECRET` e `APP_ADMIN_PASSWORD`.

| Variável | Obrigatória | Padrão | Uso |
| :--- | :---: | :--- | :--- |
| `APP_JWT_SECRET` | Sim | — | Chave HMAC UTF-8 para assinatura JWT (mín. 32 bytes para HS256). |
| `APP_JWT_EXPIRATION_MS` | Não | `86400000` | Validade do JWT e do cookie `noir_auth` em ms (24h). |
| `APP_ADMIN_PASSWORD` | Sim | — | Senha inicial do usuário `admin` criada no seed (mín. 12 caracteres). |
| `APP_UPLOAD_DIR` | Não | `uploads` | Diretório local de gravação e leitura de `/uploads/**` (`backend/uploads/` está no `.gitignore`). |
| `APP_AUTH_COOKIE_SECURE` | Não | `true` | Define o atributo `Secure` nos cookies `noir_auth` e `XSRF-TOKEN`. |
| `APP_REQUIRE_HTTPS` | Não | `false` | Redireciona requisições HTTP para HTTPS (`redirectToHttps`). |

Outras propriedades relevantes em `application.yaml`:
- `server.port: 8080` e `server.forward-headers-strategy: framework`
- `spring.jpa.hibernate.ddl-auto: update` e `show-sql: false`
- `spring.servlet.multipart.max-file-size: 5MB` e `max-request-size: 5MB`

## Execução local

**Pré-requisitos:** JDK 25+, Maven e um servidor HTTP estático para `frontend/`.

### Backend

Exporte as variáveis (ou copie `backend/.env.example` para `backend/.env` e preencha os valores):

```bash
cd backend

export APP_JWT_SECRET="$(openssl rand -base64 48)"
export APP_ADMIN_PASSWORD="$(openssl rand -base64 24)"
export APP_AUTH_COOKIE_SECURE=false   # necessário apenas em HTTP local se o navegador rejeitar cookie Secure
export APP_REQUIRE_HTTPS=false

mvn spring-boot:run
```

Sobe em `http://localhost:8080`. Como o H2 é em memória, o schema e os dados iniciais são recriados a cada inicialização.

### Frontend

Sirva `frontend/` em uma das origens permitidas no CORS (`http://localhost:5500`, `http://127.0.0.1:5500` ou `http://localhost:3000`):

```bash
cd frontend
npx serve -l 5500
```

Por padrão, o frontend aponta para `${location.protocol}//${location.hostname}:8080/api`. Para alterar, defina `window.NOIR_API_BASE` antes dos scripts. Mantenha frontend e API no mesmo host (ex.: ambos em `localhost`), pois os cookies usam `SameSite=Strict`.

Páginas: `index.html`, `product.html?id={id}`, `gallery.html` e `admin.html` (login com `admin` e o valor de `APP_ADMIN_PASSWORD`).

### Testes

Os testes em `LojaApplicationTests` cobrem carregamento de contexto, bloqueio de mutação sem CSRF, autenticação via cookie `HttpOnly` + flag `Secure` e rate limit no login. `loginIssuesHttpOnlyCookieAndCookieAuthenticatesAdmin` valida explicitamente a senha `review-only-test-password` e `Secure=true` no cookie:

```bash
cd backend
APP_JWT_SECRET="$(openssl rand -base64 48)" \
APP_ADMIN_PASSWORD="review-only-test-password" \
APP_AUTH_COOKIE_SECURE=true \
mvn test
```

## API

### Endpoints

| Método | Rota | Acesso | CSRF | Notas |
| :--- | :--- | :--- | :---: | :--- |
| `GET` | `/api/auth/csrf` | Público | — | Emite cookie `XSRF-TOKEN` e retorna `{ "token": "..." }`. |
| `POST` | `/api/auth/login` | Público | Sim | Rate limit: `8/min` por IP. Emite cookie `noir_auth`. |
| `POST` | `/api/auth/logout` | Público | Sim | Expira o cookie `noir_auth` (`Max-Age=0`). |
| `GET` | `/api/products` | Público | — | Query opcionais: `search` e `category`. Se `search` não for vazio, ignora `category`. |
| `GET` | `/api/products/featured` | Público | — | Retorna apenas produtos com `featured = true`. |
| `GET` | `/api/products/{id}` | Público | — | `404` se não encontrado. |
| `POST` | `/api/products` | `ROLE_ADMIN` | Sim | `201 Created`. |
| `PUT` | `/api/products/{id}` | `ROLE_ADMIN` | Sim | `200 OK` ou `404`. |
| `DELETE` | `/api/products/{id}` | `ROLE_ADMIN` | Sim | `204 No Content` ou `404`. |
| `POST` | `/api/orders` | Público | Sim | Rate limit: `20/min` por IP. `201 Created`. |
| `GET` | `/api/orders` | `ROLE_ADMIN` | — | Lista pedidos completos com itens. |
| `POST` | `/api/uploads` | `ROLE_ADMIN` | Sim | `multipart/form-data`, campo `file`. Retorna `{ "url": "..." }`. |
| `GET` | `/uploads/**` | Público | — | Arquivos estáticos servidos de `APP_UPLOAD_DIR`. |

### Contratos (DTOs)

- **`POST /api/auth/login`**
  - Request: `{ "username": "string*", "password": "string*" }`
  - Response (`200`): `{ "username": "string" }` (`401` se inválido)
- **`POST / PUT /api/products`** (`category`: `OUTERWEAR` | `TOPS` | `BOTTOMS` | `ACCESSORIES`)
  - Request: `{ "name": "string*", "description": "string", "price": 0.01+, "category": "ENUM*", "imageUrl": "string", "stock": 0+, "featured": false }`
  - Response: entidade `Product` (`id`, `name`, `description`, `price`, `category`, `imageUrl`, `stock`, `featured`). `category` inválida na query retorna `400`.
- **`POST /api/orders`**
  - Request: `{ "customerName": "string* (<=120)", "customerEmail": "email* (<=254)", "address": "string* (<=500)", "items": [{ "productId": 1, "quantity": "1..100" }] }` (`items`: 1 a 50 entradas)
  - Response (`201`): `{ "id": 1, "total": 0.00, "createdAt": "ISO-8601" }` (`409` sem estoque; `404` se produto inexistente)
- **`GET /api/orders`** (`ROLE_ADMIN`)
  - Response: array de `{ "id", "customerName", "customerEmail", "address", "total", "createdAt", "items": [{ "productName", "quantity", "unitPrice" }] }`
- **`POST /api/uploads`** (`ROLE_ADMIN`)
  - Valida tamanho máximo de `5MB` e `Content-Type` (`image/jpeg`, `image/png`, `image/webp`, `image/gif`). Salva como `<UUID>.<ext>` em `APP_UPLOAD_DIR` e retorna `{ "url": "<contextPath>/uploads/<arquivo>" }`.

## Segurança e regras de negócio

- **Autenticação:** sessão `STATELESS`; JWT gerado por `JwtService` e transportado exclusivamente no cookie `noir_auth` (`HttpOnly`, `SameSite=Strict`, `Path=/api`, `Secure` conforme `APP_AUTH_COOKIE_SECURE`). Tokens inválidos ou expirados são ignorados no `JwtAuthFilter` e barrados pela autorização.
- **CSRF:** `CookieCsrfTokenRepository.withHttpOnlyFalse()` com `CsrfTokenRequestAttributeHandler` (cookie `XSRF-TOKEN`, `Path=/api`, `SameSite=Strict`). Qualquer `POST`, `PUT` ou `DELETE` exige o cookie `XSRF-TOKEN` e o header `X-XSRF-TOKEN` obtidos em `GET /api/auth/csrf`.
- **Rate limit:** `ApiRateLimitFilter` (janela fixa de 1 min por `remoteAddr` + rota, cache Caffeine limitado a `10.000` entradas, `expireAfterAccess` de `15 min`, executando antes de `SecurityContextHolderFilter`). Ao exceder, responde `429 Too Many Requests` com header `Retry-After` (segundos) e `{ "message": "Limite de requisições excedido." }`.
- **CORS:** habilitado em `/api/**` com `allowCredentials = true`, métodos `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`, headers `Content-Type` e `X-XSRF-TOKEN`, e origens `http://localhost:5500`, `http://127.0.0.1:5500` e `http://localhost:3000`.
- **Pedidos:** `OrderService.create` é transacional, recalcula o `total` no servidor a partir do preço atual do banco, persiste `unitPrice` em cada `OrderItem` e decrementa o estoque.
- **Seed inicial:** `DataSeeder` cria o usuário `admin` (`ADMIN`, senha em BCrypt) se `app_users` estiver vazia e 5 produtos (2 `OUTERWEAR` com `featured = true`, 1 `BOTTOMS`, 2 `ACCESSORIES`) se `products` estiver vazia.
- **Frontend:** `gallery.js` desativa a animação 3D quando `prefers-reduced-motion: reduce` está ativo. `admin.js` tenta restaurar a sessão existente via `GET /api/orders` no carregamento.


## Autor

Guilherme Vasconcelos — [@GuiVasconcelosDev](https://github.com/GuiVasconcelosDev)