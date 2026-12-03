<h1 align="center">
   StockFlow ERP
  <br>
</h1>

<h4 align="center">Sistema de Gestão Financeira e Controle de Estoque Full-Stack</h4>

<div align="center">

[![.NET](https://img.shields.io/badge/.NET_10-512BD4?style=for-the-badge&logo=.net&logoColor=white)](https://dotnet.microsoft.com/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)


</div>

  <img src="./docs/videos/demonstracao-stockflow.gif" alt="Demonstração do StockFlow" width="100%">

<p align="center">
 Aplicação full-stack para controle de catálogo, movimentações de estoque, lançamentos financeiros e indicadores operacionais, construída com foco em engenharia de software, automação de CI e boas práticas de portfólio.
</p>


---

## Objetivos de Aprendizado

O StockFlow foi desenvolvido para praticar o ciclo completo de um software, da modelagem do banco à validação com integração contínua.

* **Integração ponta a ponta:** interface em React + TypeScript, API REST em .NET e banco relacional MySQL (`stockflow_db`).
* **Fluxo de trabalho no GitHub:** branches por tipo de alteração (`feature/`, `fix/`, `docs/`), template de Pull Request (`PULL_REQUEST_TEMPLATE.md`), issues com checklists e milestones.
* **Integração contínua:** workflows separados para o back-end (`backend-ci.yml`) e o front-end (`frontend-ci.yml`).
* **Resiliência e validação de dados:** tratamento de valores nulos (`DBNull`) no acesso ao banco, validações de regras de negócio e feedback visual com toasts e modais de confirmação.
* **Interface:** componentes responsivos com Bootstrap 5, filtros combinados, projeção de saldo em tempo real e formatação monetária em R$.

---

## Arquitetura

O sistema é organizado em três camadas: interface (React), API (ASP.NET Core) e banco de dados (MySQL).

```mermaid
flowchart LR
    subgraph FE["Front-end (React, TypeScript, Vite)"]
        direction TB
        R1["/dashboard"]
        R2["/produtos"]
        R3["/movimentacoes"]
        R4["/financeiro"]
    end

    subgraph BE["Back-end (ASP.NET Core Web API)"]
        direction TB
        C["Controllers<br/>Dashboard, Financeiro, Movimentações"]
        S["Regras de negócio e DTOs"]
        RP["Repositórios<br/>(ex.: FinanceiroRepository)"]
        C --> S --> RP
    end

    subgraph DB["MySQL (stockflow_db)"]
        direction TB
        T1[("produtos")]
        T2[("movimentacoes_estoque")]
        T3[("lancamentos_financeiros")]
    end

    FE <-->|"HTTP / JSON"| BE
    BE <-->|"MySqlConnector (ADO.NET)"| DB
```

| Item de infraestrutura | Local |
| :--- | :--- |
| Criação do esquema | `src/db/scripts/CREATE_SCHEMA.sql` |
| Dados de exemplo | `src/db/scripts/SEED.sql` |
| Banco via Docker | `src/db/docker-compose.yml` |


---

##  Funcionalidades Principais

| Módulo | Tela | Principais Recursos |
| :--- | :--- | :--- |
| **Dashboard** | `/dashboard` | Resumo financeiro consolidado, indicadores em tempo real (total em estoque, receitas, despesas, saldo acumulado) e tabela de alertas de reposição para produtos com estoque igual ou abaixo do mínimo. |
| **Produtos** | `/produtos` | Catálogo completo com busca por SKU/Nome, filtro de ativos/inativos, cadastro/edição modal e toggle imediato de status com confirmação. |
| **Movimentações** | `/movimentacoes` | Registro de `ENTRADA` e `SAIDA`, visualização de saldo atual, estoque mínimo, saldo projetado e valor estimado em R$. Modal de confirmação para saídas e integração automática com o módulo financeiro. |
| **Financeiro** | `/financeiro` | Lançamentos de `RECEITA` e `DESPESA`, novos registros manuais com validações visuais em tempo real, badges de status/origem e tabela filtrável por intervalo de datas, categoria e tipo. |

---

##  Decisões Técnicas

###  Ausência de Autenticação / Login
Para manter o foco principal nas **regras do domínio ERP** (conciliação estoque-financeiro, cálculo de saldos em tempo real e integridade relacional), a camada de autenticação (JWT / OAuth2 / Identity) foi propositalmente definida fora do escopo desta versão inicial (*v1.0*).

> **Nota**: Toda a arquitetura foi desenhada para facilitar a acoplagem futura de um middleware de autorização sem impacto nos controllers ou repositórios de negócio existentes.

###  Tratamento Resiliente de Dados
No acesso ao MySQL via `MySqlConnector`, o repositório aplica verificações explícitas `IsDBNull()` em colunas como `origem`, `movimentacao_id` e `observacao`. Essa abordagem elimina o erro comum `InvalidCastException` ao consultar registros legado ou inserções originadas por gatilhos automáticos.

---

##  Testes e Qualidade de Código

A qualidade do repositório é mantida por meio de verificações automatizadas de compilação, análise estática e suíte de testes:

### 1. Testes Automatizados no Back-end (.NET)
Utiliza-se **FluentAssertions** para testes de unidade e verificação das regras de contrato e lógica dos repositórios/DTOs.
```bash
dotnet test src/back/StockFlow.Api.Tests/
```
### 2. Front-end (React + TypeScript + Vite)
Checagem estática com **ESLint** e build de produção:

```bash
cd src/front
npm run lint
npm run build
```

###  CI/CD com GitHub Actions
Os workflows em `.github/workflows/` automatizam as validações do projeto:
* **`backend-ci.yml`**: restauração de pacotes, build e testes do back-end.
* **`frontend-ci.yml`**: instalação de dependências, lint e build do front-end.

---

##  Estrutura do Repositório

```text
mini-erp-dotnet-react/
├── .github/
│   ├── workflows/
│   │   ├── backend-ci.yml
│   │   └── frontend-ci.yml
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/
│   ├── imagens/
│   │   └── Arquitetura.jpg
│   └── videos/
│       └── demonstracao-stockflow.gif
├── src/
│   ├── back/
│   ├── db/
│   ├── front/
│   └── README.md
├── .gitignore
├── LICENSE
└── README.md
```

---

##  Instalação e Execução Local

### Pré-requisitos
* **.NET SDK**
* **Node.js** e **npm**
* **MySQL** ou **Docker**

### 1. Clonar o Repositório
```bash
git clone https://github.com/lauramorgadobastos/mini-erp-dotnet-react.git
cd mini-erp-dotnet-react
```

### 2. Subir o Banco de Dados
Suba o MySQL via Docker (`src/db/docker-compose.yml`) ou execute os scripts em `src/db/scripts/` (`CREATE_SCHEMA.sql` e `SEED.sql`) na instância local.

### 3. Executar o Back-end
```bash
dotnet run --project src/back/StockFlow.Api/StockFlow.Api.csproj
```
Por padrão, a API responde em `http://localhost:5080`.

### 4. Executar o Front-end
```bash
cd src/front
npm install
npm run dev
```
Por padrão, a aplicação abre em `http://localhost:5173`.

---

## Sobre Mim

Desenvolvido por *Laura Morgado Bastos Gomes*
Estudante de *Sistemas de Informação - PUC Minas*.

### Conecte-se comigo

Você pode me encontrar nos canais abaixo:


[![Linkedin](https://img.shields.io/badge/LinkedIn-4C1D95?style=for-the-badge&logo=linkedin&logoColor=fff)](https://www.linkedin.com/in/laura-morgado-bastos?)
[![GitHub](https://img.shields.io/badge/GitHub-4C1D95?style=for-the-badge&logo=github&logoColor=fff)](https://github.com/lauramorgadobastos)
[![Email](https://img.shields.io/badge/Email-4C1D95?style=for-the-badge&logo=gmail&logoColor=fff)](mailto:laura.bastosmorgado27@gmail.com)


##  Licença

Distribuído sob a licença **MIT**. Consulte o arquivo `LICENSE` para mais informações.

---

<div align="center">
  <sub>Desenvolvido por <b>Laura Morgado</b>.</sub>
</div>

