# PriceOps — Sistema de Monitoramento e Gestão de Preços

O **PriceOps** é uma plataforma corporativa desenvolvida para lojas de informática automatizarem o processo de monitoramento, conciliação e análise comparativa de preços de fornecedores. O sistema recebe cotações em formato PDF, extrai dados tabulares via OCR/parsing inteligente (Apache PDFBox), faz a reconciliação (de-para) com o catálogo interno e identifica variações de custos e oportunidades de compra.

---

## 🏗️ Arquitetura da Solução

A solução adota uma arquitetura em microsserviços conteinerizados, alinhada com as diretrizes do **12-Factor App**:

- **Frontend**: Aplicação SPA moderna em **React 19** e **Vite**, servida em contêiner de produção otimizado com **Nginx 1.27 Alpine** atuando como Reverse Proxy para `/api/`.
- **Backend**: API RESTful desenvolvida em **Java 17** com **Spring Boot 3.3.4**, Spring Data JPA, Hibernate e Apache PDFBox 3.0 para processamento de PDFs.
- **Banco de Dados**: **PostgreSQL 16 Alpine** com persistência em volume Docker nomeado e healthcheck nativo via `pg_isready`.
- **Orquestração**: **Docker Compose** integrando serviços em rede bridge dedicada (`priceops-network`).
- **CI/CD**: Workflows de automação com **GitHub Actions** para build, lint, execução de testes e inspeção contínua de qualidade de código no **SonarQube Cloud** com métricas de cobertura JaCoCo.

```mermaid
flowchart LR
    User([Navegador / Usuário]) -->|Porta 3000| Nginx[Frontend / Nginx Alpine]
    Nginx -->|SPA Estática| React[React 19 App]
    Nginx -->|Reverse Proxy /api/| Spring[Backend / Spring Boot 8080]
    Spring -->|JDBC 5432| Postgres[(PostgreSQL 16)]
    Spring -->|Persistência| VolumeUploads[Volume /app/uploads/pdfs]
```

---

## 📋 Pré-requisitos

Para executar a aplicação conteinerizada, você precisará apenas de:

- [Docker Engine](https://docs.docker.com/engine/install/) (versão 20.10 ou superior)
- [Docker Compose](https://docs.docker.com/compose/install/) (versão 2.0 ou superior / `docker compose`)

*(Opcional para desenvolvimento sem Docker: JDK 17, Maven 3.9+ e Node.js 20+).*

---

## 🚀 Executando com Docker Compose (Recomendado)

Siga o passo a passo abaixo para subir todo o ambiente de forma reprodutível:

### 1. Clonar o repositório
```bash
git clone https://github.com/carvalhotamires/priceops.git
cd priceops
```

### 2. Configurar as variáveis de ambiente
Copie o arquivo de exemplo para gerar o seu `.env`:
```bash
cp .env.example .env
```
*(No Windows PowerShell: `Copy-Item .env.example .env`)*

Os valores padrão já estão pré-configurados para execução local segura:
```env
POSTGRES_DB=priceops_db
POSTGRES_USER=priceops_user
POSTGRES_PASSWORD=priceops_pass
POSTGRES_PORT=5432
BACKEND_PORT=8080
PRICEOPS_UPLOAD_DIR=/app/uploads/pdfs
FRONTEND_PORT=3000
```

### 3. Iniciar todos os serviços
Execute o comando de build e subida dos contêineres:
```bash
docker compose up --build -d
```

### 4. Acompanhar a inicialização
```bash
docker compose logs -f
```
Aguarde até que o PostgreSQL atinja o status `healthy` e o Spring Boot conclua a inicialização da aplicação e carga do catálogo inicial.

---

## 🌐 Acesso aos Serviços e Endpoints

Com os contêineres em execução, os serviços estarão disponíveis em:

| Serviço | URL | Descrição |
| :--- | :--- | :--- |
| **Frontend Web** | [http://localhost:3000](http://localhost:3000) | Dashboard interativo para análise de preços, upload e reconciliação |
| **Backend REST API** | [http://localhost:8080/api/produtos](http://localhost:8080/api/produtos) | Catálogo de produtos da loja de informática (INF-01 a INF-08) |
| **Fornecedores API** | [http://localhost:8080/api/fornecedores](http://localhost:8080/api/fornecedores) | Listagem de distribuidores parceiros cadastrados |
| **Auditoria de PDFs** | [http://localhost:8080/api/importacoes-pdf/auditoria](http://localhost:8080/api/importacoes-pdf/auditoria) | Logs de auditoria com hash SHA-256 de PDFs importados |
| **Banco PostgreSQL** | `localhost:5432` | Conexão externa via ferramentas como DBeaver / pgAdmin |

---

## 🧪 Como Testar a Aplicação

O repositório já inclui arquivos de teste na raiz prontos para validação das funcionalidades:
- `tabela_cotacao_5_itens.pdf` (Cotação padrão com 5 itens de informática)
- `tabela_cotacao_modelo.pdf` (Cotação expandida)

### Fluxo de Teste Prático:
1. Abra a aplicação no navegador em [http://localhost:3000](http://localhost:3000).
2. Na aba **Upload de Cotação (PDF)**:
   - Selecione o fornecedor desejado (ex.: *All Nations Informática* ou *Pauta Distribuidora*).
   - Anexe o arquivo `tabela_cotacao_5_itens.pdf`.
   - Clique em **Enviar PDF**. O sistema irá calcular o hash SHA-256 e registrar a auditoria.
3. Na aba **Reconciliação e Pendências**:
   - Visualize os itens extraídos automaticamente do PDF.
   - Caso haja divergências de nomenclatura do fornecedor, realize a vinculação (de-para) com o produto correspondente do catálogo (`INF-01`, `INF-02`, etc.).
4. Na aba **Análise e Oportunidades**:
   - Verifique o cálculo automático de variação percentual de custos e a indicação do fornecedor com melhor preço.

---

## 💻 Executando em Ambiente de Desenvolvimento Local (Sem Docker)

Se preferir rodar os serviços localmente durante o desenvolvimento:

### Backend (Spring Boot):
```bash
cd backend
# Compilar e executar com banco H2 em memória
./mvnw clean spring-boot:run
```
*(No Windows: `.\mvnw.cmd clean spring-boot:run`)*

Para rodar os testes automatizados do backend:
```bash
./mvnw clean test
```

### Frontend (React / Vite):
```bash
cd frontend
npm install
npm run dev
```
O frontend estará acessível em `http://localhost:5173` (com proxy configurado para direcionar chamadas `/api` ao backend na porta 8080).

---

## ⚙️ Integração Contínua (CI) e Qualidade de Código

O repositório conta com automação completa via **GitHub Actions** em `.github/workflows/`:

- **CI Pipeline (`ci.yml`)**:
  - Disparado em `push` e `pull_request` nas branches `main` e `develop`.
  - **Job Backend**: Configura JDK 17 (Temurin), instala dependências de fontes Linux (PDFBox), executa suíte completa de testes e realiza o build/packaging do JAR executável (`mvnw clean package`).
  - **Job Frontend**: Configura Node.js 20, executa validação estática de código com Oxlint (`npm run lint`) e valida o build de produção (`npm run build`).
- **Análise SonarQube Cloud (`sonar.yml`)**:
  - Executa checkout com `fetch-depth: 0`.
  - Configura JDK 21 (exigência do scanner do SonarCloud) e executa o `verify` com geração de relatório de cobertura **JaCoCo**.
  - Envia a análise ao **SonarCloud** vinculada ao segredo `SONAR_TOKEN`.
