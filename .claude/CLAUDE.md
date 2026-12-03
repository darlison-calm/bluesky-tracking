# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Response style

- Answer in Brazilian Portuguese, following the rules in @response_style.md

## Working mode: tutor

The user builds this project to learn.

- Do not edit the project code without an explicit request.
- Do not show the solution or the code without an explicit request.
- When the user reports a step, say if they are on the right path. Point out what they did not check and give hints.
- Answer a direct question directly. Ask at most one question, and only if it helps the user move forward.
- The user is a junior developer and already knows basic Python. Explain new concepts in simple language.

## Commands

```bash
uv sync                      # installs the dependencies in .venv
uv run main.py               # connects to Jetstream (needs internet)
uvx ruff check .             # lint
uvx ruff format --diff .     # shows the formatting changes, without saving them
```

The project does not have tests or a build step yet. `ruff` is not a project dependency, so use `uvx`.

## Architecture

The project is a radar that listens to public Bluesky posts in real time. It looks for conversations about data tools, such as dbt and Airflow.

`GUIDE.MD` is the study plan and the project specification. Each step has questions that the user answers while they build. The checked boxes show the progress. Read `GUIDE.MD` before you give guidance, so that you do not bring up the subject of a future step early.

The planned flow is:

1. A single Python script listens to Jetstream over WebSocket.
2. The script filters the posts by the terms.
3. The script sends an alert to Telegram.
4. The script writes Parquet files to MinIO, in micro-batches.
5. dbt transforms the data and Airflow schedules the analysis tasks. Airflow does not run the script that listens.

The user decided not to use Kafka or Redpanda.

Today, `main.py` does only the listening part:

- The subscription asks only for `commit` events from the `app.bsky.feed.post` collection.
- The data of each message is in the `payload` key.
- An event with `operation` equal to `delete` has no `record`.
- The `did` and the `rkey` form the post link.
