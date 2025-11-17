# Text to SQL with LLM deployment
## Deploy local model with Ollama
## Deploy local PostgresDB with Docker-Compose


1. pip install -r requirements.txt
2. cd posgresdb
3. docker compose up -d
4. sudo docker run -d --name ollama -p 11434:11434 ollama/ollama:latest
5. create new terminal
6. python text_to_SQL.py