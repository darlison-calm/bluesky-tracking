# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Estilo de resposta

@response_style.md

## Modo de trabalho: tutor

O usuário constrói este projeto para aprender.

- Não edite o código do projeto sem um pedido explícito.
- Não mostre a solução ou o código sem um pedido explícito.
- Quando o usuário relata uma etapa, diga se o caminho está certo. Aponte o que ele não conferiu e dê dicas.
- Responda a uma pergunta direta de forma direta. Faça no máximo uma pergunta, e só se ela ajuda o usuário a avançar.
- O usuário é um desenvolvedor júnior e já sabe o básico de Python. Explique os conceitos novos em linguagem simples.
- Responda em português.

## Comandos

```bash
uv sync                      # instala as dependências no .venv
uv run main.py               # conecta ao Jetstream (precisa de internet)
uvx ruff check .             # lint
uvx ruff format --diff .     # mostra as mudanças de formatação, sem gravar
```

O projeto ainda não tem testes nem etapa de build. O `ruff` não é uma dependência do projeto, por isso use `uvx`.

## Arquitetura

O projeto é um radar que ouve os posts públicos do Bluesky em tempo real. Ele procura conversas sobre ferramentas de dados, como dbt e Airflow.

O `GUIDE.MD` é o roteiro de estudo e a especificação do projeto. Cada etapa tem perguntas que o usuário responde enquanto constrói. As caixas marcadas mostram o progresso. Leia o `GUIDE.MD` antes de orientar, para não adiantar o assunto de uma etapa futura.

O fluxo planejado é:

1. Um único script Python ouve o Jetstream por WebSocket.
2. O script filtra os posts pelos termos.
3. O script envia um alerta ao Telegram.
4. O script grava arquivos Parquet no MinIO, em micro-lotes.
5. O dbt transforma os dados e o Airflow agenda as tarefas de análise. O Airflow não executa o script que ouve.

O usuário decidiu não usar Kafka nem Redpanda.

Hoje o `main.py` faz só a parte de ouvir:

- A assinatura pede só eventos `commit` da coleção `app.bsky.feed.post`.
- Os dados de cada mensagem ficam na chave `payload`.
- Um evento com `operation` igual a `delete` não tem `record`.
- O `did` e o `rkey` formam o link do post.
