# Scalability & Security Note

## Current Architecture
The current implementation uses FastAPI (asynchronous Python) which provides high performance. The database is abstracted via SQLAlchemy, allowing for easy switching between SQLite (dev) and PostgreSQL (prod).

## Path to Scale
1. **Database**: Switch `sqlite:///./test.db` to a PostgreSQL instance on AWS RDS. Enable connection pooling in SQLAlchemy.
2. **Containerization**: Dockerize the application to ensure consistent environments and easy deployment to ECS or Kubernetes.
3. **Caching**: Implement Redis to cache the `GET /tasks` endpoint to reduce database load.
4. **Load Balancing**: Deploy multiple instances of the FastAPI app behind an Nginx load balancer.
5. **Security**: Move the `SECRET_KEY` to environment variables (.env file).
