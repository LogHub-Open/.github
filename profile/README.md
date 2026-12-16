<div align="center">

<img src="./assets/logo.png" width="112" height="112" alt="LogHub Open" />

# LogHub Open

**Plataforma open source para coleta, centralização e análise de logs**

[![GitHub Org](https://img.shields.io/badge/GitHub-LogHub--Open-6366F1?logo=github&logoColor=white)](https://github.com/LogHub-Open)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-7C3AED)](https://github.com/LogHub-Open/.github/blob/main/CONTRIBUTING.md)

</div>

---

## O que é a LogHub Open?

A **LogHub Open** é uma organização focada em ferramentas open source para **observabilidade e gerenciamento de logs**. Nosso objetivo é fornecer soluções acessíveis, escaláveis e fáceis de integrar para times de desenvolvimento e operações.

## 🚀 Hospede você mesmo

Uma imagem Docker com a API, a interface e o banco (SQLite por padrão, PostgreSQL opcional):

```bash
docker run -d --name loghub -p 8080:8080 -v loghub-data:/data ghcr.io/loghub-open/loghub:latest
```

**[Guia de self-hosting →](https://github.com/LogHub-Open/loghub/blob/main/docs/self-hosting.md)**

## 🌐 Projetos

| Repositório | Descrição | Stack |
|-------------|-----------|-------|
| [**loghub**](https://github.com/LogHub-Open/loghub)<br>![issues](https://img.shields.io/github/issues/LogHub-Open/loghub?color=6366F1&label=issues)&nbsp;![prs](https://img.shields.io/github/issues-pr/LogHub-Open/loghub?color=7C3AED&label=PRs)&nbsp;![last commit](https://img.shields.io/github/last-commit/LogHub-Open/loghub?color=8B5CF6&label=commit) | O servidor: ingestão, consulta, interface web e a imagem Docker | Java 17, Spring Boot, React 19, SQLite/PostgreSQL |
| [**loghub-sdk-java**](https://github.com/LogHub-Open/loghub-sdk-java)<br>![issues](https://img.shields.io/github/issues/LogHub-Open/loghub-sdk-java?color=6366F1&label=issues)&nbsp;![prs](https://img.shields.io/github/issues-pr/LogHub-Open/loghub-sdk-java?color=7C3AED&label=PRs)&nbsp;![last commit](https://img.shields.io/github/last-commit/LogHub-Open/loghub-sdk-java?color=8B5CF6&label=commit) | Appender do Logback, no Maven Central (`io.github.loghub-open:loghub-logger`) | Java 17, Logback |
| [**loghub-sdk-node**](https://github.com/LogHub-Open/loghub-sdk-node)<br>![issues](https://img.shields.io/github/issues/LogHub-Open/loghub-sdk-node?color=6366F1&label=issues)&nbsp;![prs](https://img.shields.io/github/issues-pr/LogHub-Open/loghub-sdk-node?color=7C3AED&label=PRs)&nbsp;![last commit](https://img.shields.io/github/last-commit/LogHub-Open/loghub-sdk-node?color=8B5CF6&label=commit) | Transport do pino, no npm (`@loghub-open/pino`) | Node.js, pino |

<sub>`loghub-api` e `loghub-ui` estão arquivados: o código foi para o `loghub`.</sub>

### Arquitetura

```mermaid
flowchart LR
    subgraph Apps["🖥️ Suas aplicações"]
        J["Java + loghub-sdk-java"]
        N["Node + @loghub-open/pino"]
        O["Qualquer linguagem<br>POST HTTP"]
    end
    subgraph LogHub["📦 ghcr.io/loghub-open/loghub"]
        API[API]
        UI[Interface web]
        DB[("SQLite ou PostgreSQL")]
        API --> DB
        UI --> API
    end
    J -->|HTTP + X-API-KEY| API
    N -->|HTTP + X-API-KEY| API
    O -->|HTTP + X-API-KEY| API

    classDef app fill:#6366F1,color:#fff,stroke:none
    classDef hub fill:#8B5CF6,color:#fff,stroke:none
    class J,N,O app
    class API,UI,DB hub
```

Qualquer aplicação manda logs com um `POST /api/logs` em JSON. Os SDKs fazem isso em lote, em
segundo plano, sem travar a aplicação. Para outras linguagens, veja o
[guia de integração](https://github.com/LogHub-Open/loghub/blob/main/docs/integracao.md).

## 🤝 Contribuindo

Adoramos contribuições! Seja reportando bugs, sugerindo funcionalidades ou enviando PRs.

1. Leia nosso [Guia de Contribuição](https://github.com/LogHub-Open/.github/blob/main/CONTRIBUTING.md)
2. Confira nosso [Código de Conduta](https://github.com/LogHub-Open/.github/blob/main/CODE_OF_CONDUCT.md)
3. Abra uma issue ou PR no repositório desejado

## 💬 Comunidade

- Encontrou um bug? Abra uma **issue** no repositório correspondente.
- Tem uma ideia? Use as **Discussions** do projeto.
- Questões de segurança? Veja nossa [Política de Segurança](https://github.com/LogHub-Open/.github/blob/main/SECURITY.md).

---

<div align="center">
  <sub>Feito com ❤️ pela comunidade LogHub Open</sub>
</div>
