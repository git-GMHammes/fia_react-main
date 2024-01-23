# FIA Main Payment React Integration System

Sistema de Integração de Pagamentos de Insumos para Apresentações - Federação Internacional Automobilística

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![PHP](https://img.shields.io/badge/PHP-8.1+-purple.svg)
![React](https://img.shields.io/badge/React-18.0+-blue.svg)

## 📋 Sobre o Projeto

O **FIA Main Payment React Integration System** é uma solução completa para gerenciamento e processamento de pagamentos relacionados aos insumos necessários para apresentações e eventos da Federação Internacional Automobilística (FIA). O sistema oferece integração com múltiplos gateways de pagamento, gestão de fornecedores, controle de estoque e relatórios financeiros.

### Objetivos Principais

- Automatizar o processo de pagamento de insumos para eventos FIA
- Integrar múltiplos métodos de pagamento (PIX, Boleto, Cartão de Crédito/Débito)
- Gerenciar fornecedores e categorias de insumos
- Controlar histórico de transações e comprovantes
- Gerar relatórios financeiros e de compras
- Garantir segurança e conformidade nas transações

---

## 🚀 Funcionalidades

### Módulo de Pagamentos

- ✅ Integração com múltiplos gateways de pagamento
- ✅ Suporte a PIX, Boleto Bancário, Cartão de Crédito e Débito
- ✅ Processamento assíncrono de pagamentos
- ✅ Webhooks para notificações de status
- ✅ Geração de comprovantes em PDF
- ✅ Rastreamento de status de transações

### Módulo de Insumos

- ✅ Cadastro de insumos e categorias
- ✅ Controle de estoque e disponibilidade
- ✅ Gestão de fornecedores
- ✅ Histórico de compras por evento
- ✅ Alertas de reposição de estoque

### Módulo de Eventos

- ✅ Cadastro de eventos FIA
- ✅ Planejamento de insumos necessários
- ✅ Orçamento e controle de custos
- ✅ Relatórios por evento

### Módulo Administrativo

- ✅ Dashboard com métricas financeiras
- ✅ Relatórios de pagamentos
- ✅ Gestão de usuários e permissões
- ✅ Auditoria de transações
- ✅ Exportação de dados (CSV, PDF, Excel)

---

## 🛠️ Tecnologias Utilizadas

### Backend

- **PHP 8.1+** - Linguagem de programação
- **CodeIgniter 4** - Framework PHP para API REST
- **MySQL 8.0+** - Banco de dados relacional
- **JWT (JSON Web Tokens)** - Autenticação e autorização
- **Composer** - Gerenciador de dependências PHP

### Frontend

- **React 18.0+** - Biblioteca JavaScript para interfaces
- **React Router DOM** - Navegação entre páginas
- **Axios** - Cliente HTTP para requisições
- **React Hook Form** - Gerenciamento de formulários
- **TailwindCSS / Material-UI** - Estilização de componentes
- **React Query** - Gerenciamento de estado e cache

### Integrações de Pagamento (Exemplos)

- **MercadoPago API** - Gateway de pagamento latino-americano
- **PagSeguro API** - Solução de pagamentos brasileira
- **Stripe API** - Gateway internacional
- **API Banco do Brasil** - PIX e boletos
- **API Itaú** - Soluções bancárias
- **Simulador de Pagamentos** - Para ambiente de desenvolvimento

### Ferramentas de Desenvolvimento

- **Docker** - Containerização da aplicação
- **Git** - Controle de versão
- **Postman** - Testes de API
- **MySQL Workbench** - Gerenciamento de banco de dados

---

## 📦 Requisitos do Sistema

### Requisitos Mínimos

- PHP >= 8.1
- Node.js >= 16.x
- npm >= 8.x ou Yarn >= 1.22
- MySQL >= 8.0
- Composer >= 2.0
- Apache 2.4+ ou Nginx 1.18+
- SSL Certificate (recomendado para produção)

### Extensões PHP Necessárias

```
- php-curl
- php-mbstring
- php-json
- php-mysql
- php-xml
- php-intl
- php-gd
```

---

## 🔧 Instalação e Configuração

### 1. Clone o Repositório

```bash
git clone https://github.com/seu-usuario/fia_react-main.git
cd fia_react-main
```

### 2. Configuração do Backend (API)

```bash
# Navegar para o diretório do backend
cd backend

# Instalar dependências PHP
composer install

# Copiar arquivo de ambiente
cp env .env

# Editar configurações do banco de dados
nano .env
```

**Configurações importantes no .env:**

```env
# Database
database.default.hostname = localhost
database.default.database = fia_payments
database.default.username = seu_usuario
database.default.password = sua_senha
database.default.DBDriver = MySQLi

# App
app.baseURL = 'http://localhost:8080'
app.forceGlobalSecureRequests = false

# JWT
jwt.secret = 'sua-chave-secreta-muito-forte'
jwt.expire = 3600

# Payment Gateways
mercadopago.public_key = 'seu_public_key'
mercadopago.access_token = 'seu_access_token'

pagseguro.email = 'seu@email.com'
pagseguro.token = 'seu_token'

stripe.publishable_key = 'seu_publishable_key'
stripe.secret_key = 'seu_secret_key'
```

**Executar migrations:**

```bash
php spark migrate
php spark db:seed InitialDataSeeder
```

**Iniciar servidor de desenvolvimento:**

```bash
php spark serve
# API estará disponível em http://localhost:8080
```

### 3. Configuração do Frontend (React)

```bash
# Navegar para o diretório do frontend
cd ../frontend

# Instalar dependências
npm install
# ou
yarn install

# Copiar arquivo de ambiente
cp .env.example .env

# Editar configurações da API
nano .env
```

**Configurações no .env:**

```env
REACT_APP_API_URL=http://localhost:8080/api
REACT_APP_API_VERSION=v1
REACT_APP_ENVIRONMENT=development
```

**Iniciar servidor de desenvolvimento:**

```bash
npm start
# ou
yarn start
# Aplicação estará disponível em http://localhost:3000
```

---

## 📁 Estrutura do Projeto

```
fia_react-main/
│
├── backend/                        # API REST em CodeIgniter 4
│   ├── app/
│   │   ├── Config/                # Configurações
│   │   ├── Controllers/           # Controladores da API
│   │   │   ├── AuthController.php
│   │   │   ├── PaymentController.php
│   │   │   ├── InsumoController.php
│   │   │   ├── EventController.php
│   │   │   └── ReportController.php
│   │   ├── Models/                # Modelos de dados
│   │   │   ├── UserModel.php
│   │   │   ├── PaymentModel.php
│   │   │   ├── InsumoModel.php
│   │   │   ├── SupplierModel.php
│   │   │   └── EventModel.php
│   │   ├── Libraries/             # Bibliotecas customizadas
│   │   │   ├── JWTLibrary.php
│   │   │   ├── PaymentGateway/
│   │   │   │   ├── MercadoPago.php
│   │   │   │   ├── PagSeguro.php
│   │   │   │   └── Stripe.php
│   │   │   └── PDFGenerator.php
│   │   ├── Filters/               # Filtros (autenticação, CORS)
│   │   └── Database/
│   │       ├── Migrations/        # Migrations do banco
│   │       └── Seeds/             # Seeds de dados
│   ├── public/
│   ├── writable/
│   ├── tests/
│   └── composer.json
│
├── frontend/                       # Aplicação React
│   ├── public/
│   ├── src/
│   │   ├── components/            # Componentes reutilizáveis
│   │   │   ├── Layout/
│   │   │   ├── Forms/
│   │   │   ├── Tables/
│   │   │   └── Modals/
│   │   ├── pages/                 # Páginas da aplicação
│   │   │   ├── Auth/
│   │   │   ├── Dashboard/
│   │   │   ├── Payments/
│   │   │   ├── Insumos/
│   │   │   ├── Events/
│   │   │   └── Reports/
│   │   ├── services/              # Serviços de API
│   │   │   ├── api.js
│   │   │   ├── authService.js
│   │   │   ├── paymentService.js
│   │   │   └── insumoService.js
│   │   ├── hooks/                 # Custom hooks
│   │   ├── context/               # Context API
│   │   ├── utils/                 # Funções utilitárias
│   │   ├── assets/                # Imagens, ícones
│   │   ├── App.js
│   │   └── index.js
│   ├── package.json
│   └── README.md
│
├── database/
│   ├── schema.sql                 # Schema completo do banco
│   └── sample_data.sql            # Dados de exemplo
│
├── docs/                          # Documentação
│   ├── API_DOCUMENTATION.md
│   ├── PAYMENT_INTEGRATION.md
│   └── DEPLOYMENT.md
│
├── docker/                        # Configurações Docker
│   ├── docker-compose.yml
│   ├── Dockerfile.backend
│   └── Dockerfile.frontend
│
└── README.md                      # Este arquivo
```

---

## 🔌 Endpoints da API

### Autenticação

```
POST   /api/auth/login              - Login de usuário
POST   /api/auth/register           - Registro de novo usuário
POST   /api/auth/refresh            - Renovar token JWT
POST   /api/auth/logout             - Logout
GET    /api/auth/me                 - Dados do usuário autenticado
```

### Pagamentos

```
GET    /api/payments                - Listar pagamentos
GET    /api/payments/:id            - Detalhes de um pagamento
POST   /api/payments                - Criar novo pagamento
PUT    /api/payments/:id            - Atualizar pagamento
DELETE /api/payments/:id            - Cancelar pagamento
POST   /api/payments/:id/process    - Processar pagamento
GET    /api/payments/:id/receipt    - Gerar comprovante PDF
POST   /api/payments/webhook        - Webhook de notificação
```

### Insumos

```
GET    /api/insumos                 - Listar insumos
GET    /api/insumos/:id             - Detalhes de um insumo
POST   /api/insumos                 - Criar novo insumo
PUT    /api/insumos/:id             - Atualizar insumo
DELETE /api/insumos/:id             - Deletar insumo
GET    /api/insumos/categories      - Listar categorias
GET    /api/insumos/stock           - Relatório de estoque
```

### Fornecedores

```
GET    /api/suppliers               - Listar fornecedores
GET    /api/suppliers/:id           - Detalhes de um fornecedor
POST   /api/suppliers               - Criar novo fornecedor
PUT    /api/suppliers/:id           - Atualizar fornecedor
DELETE /api/suppliers/:id           - Deletar fornecedor
```

### Eventos

```
GET    /api/events                  - Listar eventos FIA
GET    /api/events/:id              - Detalhes de um evento
POST   /api/events                  - Criar novo evento
PUT    /api/events/:id              - Atualizar evento
DELETE /api/events/:id              - Deletar evento
GET    /api/events/:id/budget       - Orçamento do evento
```

### Relatórios

```
GET    /api/reports/payments        - Relatório de pagamentos
GET    /api/reports/purchases       - Relatório de compras
GET    /api/reports/suppliers       - Relatório de fornecedores
GET    /api/reports/events          - Relatório de eventos
POST   /api/reports/export          - Exportar relatório (CSV/PDF)
```

---

## 💳 Integrações de Pagamento

### Gateways Suportados

#### 1. MercadoPago

- PIX
- Boleto Bancário
- Cartão de Crédito/Débito
- Parcelamento

#### 2. PagSeguro

- PIX
- Boleto
- Cartão de Crédito
- Transferência Bancária

#### 3. Stripe

- Cartões Internacionais
- Apple Pay
- Google Pay

#### 4. Bancos Brasileiros

- Banco do Brasil (PIX/Boleto)
- Itaú (PIX/Boleto)
- Bradesco (PIX/Boleto)

### Fluxo de Pagamento

```
1. Usuário seleciona insumos e fornecedor
2. Sistema calcula valor total
3. Usuário escolhe método de pagamento
4. API cria transação no gateway
5. Usuário completa pagamento
6. Gateway envia webhook de confirmação
7. Sistema atualiza status do pagamento
8. Sistema gera comprovante
9. Notificação enviada ao usuário
```

### Configuração de Webhooks

Todas as URLs de webhook devem apontar para:

```
https://seu-dominio.com/api/payments/webhook
```

Configure os eventos:

- `payment.created`
- `payment.approved`
- `payment.rejected`
- `payment.refunded`

---

## 📊 Banco de Dados

### Principais Tabelas

```sql
-- Usuários
users (id, name, email, password, role, created_at)

-- Pagamentos
payments (id, user_id, supplier_id, event_id, amount, status, payment_method, gateway, transaction_id, created_at)

-- Insumos
insumos (id, name, description, category_id, unit_price, stock, supplier_id, created_at)

-- Categorias de Insumos
insumo_categories (id, name, description)

-- Fornecedores
suppliers (id, name, cnpj, email, phone, address, created_at)

-- Eventos FIA
events (id, name, location, start_date, end_date, budget, status, created_at)

-- Itens do Pagamento
payment_items (id, payment_id, insumo_id, quantity, unit_price, total)

-- Logs de Transação
transaction_logs (id, payment_id, status, message, response_data, created_at)
```

### Diagrama ER

O diagrama completo está disponível em `/docs/database_diagram.png`

---

## 🧪 Testes

### Backend (PHP)

```bash
cd backend
./vendor/bin/phpunit tests/
```

### Frontend (React)

```bash
cd frontend
npm test
# ou
yarn test
```

---

## 🐳 Docker

### Iniciar com Docker Compose

```bash
docker-compose up -d
```

Os serviços estarão disponíveis em:

- Frontend: http://localhost:3000
- Backend API: http://localhost:8080
- MySQL: localhost:3306
- phpMyAdmin: http://localhost:8081

### Parar containers

```bash
docker-compose down
```

---

## 📚 Documentação Adicional

- [Documentação da API](./docs/API_DOCUMENTATION.md)
- [Guia de Integração de Pagamentos](./docs/PAYMENT_INTEGRATION.md)
- [Manual de Deploy](./docs/DEPLOYMENT.md)
- [Guia de Contribuição](./CONTRIBUTING.md)

---

## 🔒 Segurança

- ✅ Autenticação JWT com expiração de tokens
- ✅ Senhas criptografadas com bcrypt
- ✅ Validação de dados em todas as requisições
- ✅ Proteção contra SQL Injection
- ✅ Proteção contra XSS
- ✅ CORS configurado adequadamente
- ✅ HTTPS obrigatório em produção
- ✅ Rate limiting em endpoints sensíveis
- ✅ Logs de auditoria para transações financeiras

---

## 🚀 Deploy

### Produção

1. Configure variáveis de ambiente de produção
2. Build do frontend: `npm run build`
3. Configure servidor web (Apache/Nginx)
4. Configure SSL/TLS
5. Execute migrations no banco de produção
6. Configure cron jobs para tarefas agendadas

### Ambientes Recomendados

- **Servidor Web**: Apache 2.4+ ou Nginx 1.18+
- **PHP**: 8.1+ com FPM
- **Banco de Dados**: MySQL 8.0+ ou MariaDB 10.6+
- **SSL**: Let's Encrypt ou certificado comercial
- **Servidor**: VPS ou Cloud (AWS, Google Cloud, Azure)

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor, siga os passos:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

---

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👥 Autores

- **Seu Nome** - _Desenvolvimento Inicial_ - [GitHub](https://github.com/seu-usuario)

---

## 📞 Suporte

Para suporte, envie um email para suporte@fia-payments.com ou abra uma issue no GitHub.

---

## 🙏 Agradecimentos

- Federação Internacional Automobilística (FIA)
- Comunidade CodeIgniter
- Comunidade React
- Todos os contribuidores do projeto

---

## 📈 Roadmap

### Versão 1.1 (Próxima)

- [ ] Integração com mais gateways de pagamento
- [ ] App mobile (React Native)
- [ ] Sistema de notificações push
- [ ] Relatórios avançados com gráficos

### Versão 2.0 (Futuro)

- [ ] Inteligência artificial para previsão de custos
- [ ] Sistema de aprovação multi-nível
- [ ] Integração com ERP
- [ ] Dashboard em tempo real com WebSockets

---

**Desenvolvido com ❤️ para a Federação Internacional Automobilística**
