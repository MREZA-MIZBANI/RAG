# Document Question Answering System (RAG) | Django & LangChain

An intelligent document management and question-answering application built with **Django**, **LangChain**, and **Large Language Models (LLMs)**.

The system enables users to manage DOCX documents and interact with their content through natural language queries using a Retrieval-Augmented Generation (RAG) pipeline.

## Prerequisites

- Docker and Docker Compose
- An [OpenRouter](https://openrouter.ai/) account and API key

## Installation & Setup

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd <project-directory>
   ```

2. Create a `.env` file in the project root (alongside `manage.py`) and configure the required environment variables:

   ```env
   OPENROUTER_API_KEY=your_api_key_here
   SECRET_KEY=your_django_secret_key
   ```

3. Build and start the application using Docker Compose:

   ```bash
   docker-compose up --build -d
   ```

4. Apply database migrations:

   ```bash
   docker-compose exec web python manage.py migrate
   ```

5. Create a Django superuser:

   ```bash
   docker-compose exec web python manage.py createsuperuser
   ```

6. Access the Django admin panel:

   **http://localhost:8000/admin**

## Tech Stack

- **Backend:** Python, Django
- **LLM Integration:** LangChain, OpenRouter
- **Architecture:** Retrieval-Augmented Generation (RAG)
- **Containerization:** Docker, Docker Compose
- **Document Format:** DOCX
