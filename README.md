# Tiny local RAG

A lightweight local RAG app for chatting with your own documents. Place files in the `data/` directory, index them locally with FastEmbed, store the vectors in Qdrant, and ask questions about the content through a simple chat interface.

![Tiny Local RAG chat interface](screenshot.png)

## Supported data types

The ingestion script handles common text-based and document files, including:

- `.txt`
- `.md`
- `.csv`
- `.json`
- `.log`
- `.pdf`

## Run the app

### Prerequisite

Add your files to the `data/` directory before starting the app.

### Start the app

```bash
# cp -a $HOME/Documents/*.{pdf,md} ./data
docker compose up --build -d
```

Then open:

- (http://localhost:3000)[React client]
- (http://localhost:8000/doc)[API docs]
- (http://localhost:6333/dashboard)[Qdrant dashboard]


## Architecture

- React frontend on port 3000
- FastAPI backend on port 8000
- Qdrant vector database on port 6333
- Local embeddings using `fastembed`
- User content mounted from `./data` into the server container

## Reindex manually

If you change files in `data/` and want to refresh the index:

```bash
docker compose exec server python scripts/load_user_data.py
```

## Notes

- No external API key is required
- The app is intentionally generic and works for user-owned files
