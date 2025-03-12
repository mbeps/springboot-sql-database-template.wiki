# Docker Setup for PostgreSQL with Spring Boot

I'll create the necessary Docker configuration files for PostgreSQL and update your Spring Boot application to connect to it.

## 1. Docker Compose Setup for PostgreSQL

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: spring-postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: mydatabase
      POSTGRES_USER: dbuser
      POSTGRES_PASSWORD: dbpassword
      PGDATA: /var/lib/postgresql/data/pgdata
    volumes:
      - postgres-data:/var/lib/postgresql/data
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U dbuser -d mydatabase"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres-data:
```

## 2. Update Spring Boot Configuration

```yaml
spring:
  application:
    name: my-spring-project
  
  # Database Configuration for Docker
  datasource:
    url: jdbc:postgresql://localhost:5432/mydatabase
    username: dbuser
    password: dbpassword
    driver-class-name: org.postgresql.Driver
  
  # JPA/Hibernate Configuration
  jpa:
    hibernate:
      ddl-auto: update  # Options: create, create-drop, update, validate, none
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.PostgreSQLDialect
  
  # Logging Configuration
  logging:
    level:
      org.hibernate.SQL: DEBUG
      org.hibernate.type.descriptor.sql.BasicBinder: TRACE
      com.example.demo: DEBUG

# Server Configuration
server:
  port: 8080
  servlet:
    context-path: /api
```

Let's update the application.yaml to connect to the Docker PostgreSQL container:



## 3. Complete Setup Instructions

Follow these steps to set up and run PostgreSQL with Docker:

### Step 1: Create Docker Compose File

Create a file named `docker-compose.yaml` in your project root directory with the content provided above.

### Step 2: Start PostgreSQL Container

Open a terminal in your project directory and run:

```bash
docker-compose up -d
```

This command starts PostgreSQL in detached mode (-d flag), running in the background.

### Step 3: Verify PostgreSQL is Running

Check if the container is running:

```bash
docker ps
```

You should see the `spring-postgres` container listed and running.

To check the logs:

```bash
docker logs spring-postgres
```

### Step 4: Connect to PostgreSQL (Optional)

If you need to connect to the PostgreSQL instance directly:

```bash
docker exec -it spring-postgres psql -U dbuser -d mydatabase
```

This opens the PostgreSQL interactive terminal where you can run SQL commands.

### Step 5: Run Your Spring Boot Application

Now that PostgreSQL is running, you can start your Spring Boot application. It will connect to the PostgreSQL instance running in Docker using the updated configuration.

```bash
./gradlew bootRun
```

### Step 6: Stopping the Container

When you're done, you can stop the PostgreSQL container:

```bash
docker-compose down
```

To stop the container but preserve the data volume:

```bash
docker-compose stop
```

To stop and remove the container along with the volume (deletes all data):

```bash
docker-compose down -v
```

## 4. Additional Information

### Data Persistence

The PostgreSQL data is stored in a Docker volume named `postgres-data`. This ensures your data persists even if you stop or remove the container.

### Environment Variables

The PostgreSQL container uses these environment variables:
- `POSTGRES_DB`: Database name (mydatabase)
- `POSTGRES_USER`: Database username (dbuser)
- `POSTGRES_PASSWORD`: Database password (dbpassword)

### Port Mapping

PostgreSQL is exposed on the standard port 5432, which is mapped to port 5432 on your host machine.

### Health Check

The Docker Compose file includes a health check that ensures PostgreSQL is properly initialized and ready to accept connections.

### Application Configuration

Your Spring Boot application is configured to connect to PostgreSQL at `localhost:5432`, which works because the Docker container's port is mapped to your host machine.

## 5. Troubleshooting

If you encounter issues:

1. **Port Conflict**: If port 5432 is already in use, change the port mapping in the docker-compose.yaml file (e.g., "5433:5432").

2. **Connection Issues**: Ensure the application.yaml connection details match what's in the docker-compose.yaml file.

3. **Container Not Starting**: Check the logs with `docker logs spring-postgres`.

4. **Database Not Initializing**: The first time you run the container, it might take a moment to initialize the database.

The setup is now complete, and your Spring Boot application should be able to connect to the PostgreSQL instance running in Docker.