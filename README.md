

## Run

```bash
docker compose up -d
```
> Note: wait for LLM model download and UI model recognition.

## Normal Usage

Access prompt UI at `http://localhost:3000`

## API Usage

Generate:
```bash
curl http://localhost:11434/api/generate -d '{
  "model": "qwen2.5-coder:7b",
  "prompt": "Write a Python HTTP server",
  "stream": false
}'
```

Chat:
```bash
curl http://localhost:11434/api/chat -d '{
  "model": "qwen2.5-coder:7b",
  "messages": [
    {
      "role": "user",
      "content": "Write a Dockerfile for FastAPI"
    }
  ],
  "stream": false
}'
```

## Add Web UI

Add this to `docker-compose.yml` :
```yml
open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: unless-stopped

    ports:
      - "3000:8080"

    environment:
      - OLLAMA_BASE_URL=http://ollama:11434

    depends_on:
      - ollama
```
