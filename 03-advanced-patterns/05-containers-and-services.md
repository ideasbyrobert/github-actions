# Containers and Services: Testing with Real Dependencies

## The Core Truth
Your app doesn't run in isolation. It needs databases, caches, message queues. GitHub Actions lets you run these services right in your workflow. No mocking. Real testing.

## The Networking Rules

**Container Job** → Services accessed by name:
```yaml
DATABASE_URL: postgres://user:pass@postgres:5432/db  # Service name
REDIS_URL: redis://redis:6379                        # Service name
```

**Runner Job** → Services accessed via localhost:
```yaml
DATABASE_URL: postgres://user:pass@localhost:5432/db  # Localhost
REDIS_URL: redis://localhost:6379                     # Localhost
```

Remember this. It's the #1 source of connection errors.

## Service Containers: The Database Pattern

### Basic PostgreSQL Setup
```yaml
name: Test with Database
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: testdb
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Run tests
        run: npm test
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/testdb
```

**What's happening**:
- `services` creates a PostgreSQL container
- `--health-cmd` waits until it's ready
- `ports` maps container port to host
- Your tests connect via localhost

### Real-World Example: Python App with a Postgres Service

Let's make this concrete. Here is a complete example of a Python Flask application that connects to a PostgreSQL database service to run integration tests.

#### The Goal
We want to test that our Python application can successfully connect to a real database and perform a simple query.

#### The Files

First, let's assume we have a simple Flask app in `app.py`:

```python
# app.py
import os
import psycopg2
from flask import Flask

app = Flask(__name__)

def get_db_connection():
    conn = psycopg2.connect(
        host=os.environ.get('POSTGRES_HOST'),
        database=os.environ.get('POSTGRES_DB'),
        user=os.environ.get('POSTGRES_USER'),
        password=os.environ.get('POSTGRES_PASSWORD'))
    return conn

@app.route('/')
def index():
    try:
        conn = get_db_connection()
        db_version = conn.cursor().execute('SELECT version()')
        conn.close()
        return f"<h1>Success!</h1><p>Connected to PostgreSQL.</p>"
    except Exception as e:
        return f"<h1>Error</h1><p>Could not connect to database: {e}</p>", 500

# A simple test function, could be in a separate test file
def test_db_connection():
    """This function is what our CI will run."""
    assert os.environ.get('POSTGRES_HOST'), "POSTGRES_HOST env var not set"
    conn = get_db_connection()
    assert conn.status == 1 # 1 == STATUS_READY
    conn.close()
    print("Database connection successful!")

if __name__ == '__main__':
    # This part is for local execution, not used by CI directly
    app.run(host='0.0.0.0', port=5000)
```

And its dependencies in `requirements.txt`:
```
Flask==3.0.0
psycopg2-binary==2.9.9
```

#### The Workflow

Now, here's the workflow that tests this application using a service container.

```yaml
name: Test Python App with Postgres Service

on: [push, pull_request]

jobs:
  test-with-service:
    runs-on: ubuntu-latest

    # 1. Define the service container
    services:
      # The 'postgres' key is the hostname for the service
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_USER: testuser
          POSTGRES_PASSWORD: testpassword
          POSTGRES_DB: testdb
        # Health check to wait until Postgres is ready
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          # Map port 5432 on the service to 5432 on the host runner
          - 5432:5432

    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'

      - name: Install Python dependencies
        run: pip install -r requirements.txt

      - name: Run Database Connection Test
        # 2. Set environment variables for the Python script
        # Note: We use 'localhost' because the job runs on the host runner,
        # not inside a container. The service's port is mapped to the host.
        env:
          POSTGRES_HOST: localhost
          POSTGRES_PORT: 5432 # The port mapped from the service
          POSTGRES_DB: testdb
          POSTGRES_USER: testuser
          POSTGRES_PASSWORD: testpassword
        # 3. Run the test
        run: python -c 'from app import test_db_connection; test_db_connection()'
```

#### How It Works: The Key Connections

1.  **`services.postgres`**: This block tells GitHub Actions to start a `postgres:15-alpine` Docker container *before* the `steps` begin.
2.  **Hostname is `localhost`**: Because the `steps` run on the `ubuntu-latest` host machine, the Python script connects to `localhost`. The `ports: - 5432:5432` mapping makes the service's port 5432 available on the host's port 5432.
3.  **`env` Variables**: The workflow passes the database credentials and connection info to the Python script via environment variables. This is a best practice, avoiding hardcoded secrets.
4.  **Health Check**: The `options` block is critical. It prevents the `steps` from starting until the PostgreSQL server inside the container is fully initialized and ready to accept connections. Without this, you would get "connection refused" errors.

This pattern gives you a high-fidelity integration test. You're not mocking the database; you're testing against the real thing, catching integration issues early.

### Multiple Services
```yaml
services:
  postgres:
    image: postgres:15
    env:
      POSTGRES_PASSWORD: postgres
    ports:
      - 5432:5432
      
  redis:
    image: redis:7
    ports:
      - 6379:6379
    options: >-
      --health-cmd "redis-cli ping"
      --health-interval 10s
      
  rabbitmq:
    image: rabbitmq:3
    ports:
      - 5672:5672
    env:
      RABBITMQ_DEFAULT_USER: user
      RABBITMQ_DEFAULT_PASS: pass
```

Your app now has a full stack to test against.

## Container Jobs: Run Everything in Docker

### Basic Container Job
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: node:20
      env:
        NODE_ENV: test
    
    steps:
      - uses: actions/checkout@v4
      - run: npm test
```

**Why use this**:
- Exact same environment as production
- Pre-configured with specific tools
- Smaller than VM, faster to start

### Container with Services
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    container: node:20
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
    
    steps:
      - uses: actions/checkout@v4
      - run: npm test
        env:
          DATABASE_URL: postgres://postgres:postgres@postgres:5432/test
          # Note: hostname is 'postgres', not 'localhost'!
```

**The key difference**: Inside a container, services are accessed by name, not localhost.

## Private Registry Authentication

### Using Private Service Images
```yaml
services:
  database:
    image: ghcr.io/myorg/custom-postgres:latest
    credentials:
      username: ${{ github.actor }}
      password: ${{ secrets.GITHUB_TOKEN }}
    env:
      POSTGRES_PASSWORD: postgres
      
  app:
    image: myregistry.azurecr.io/myapp:latest
    credentials:
      username: ${{ secrets.AZURE_REGISTRY_USERNAME }}
      password: ${{ secrets.AZURE_REGISTRY_PASSWORD }}
    ports:
      - 8080:8080
```

### Docker Hub Rate Limits
```yaml
# Authenticate to avoid rate limits
services:
  redis:
    image: redis:latest
    credentials:
      username: ${{ secrets.DOCKERHUB_USERNAME }}
      password: ${{ secrets.DOCKERHUB_TOKEN }}
```

## Volume Mounting and Data Persistence

### Persistent Database Data
```yaml
services:
  postgres:
    image: postgres:15
    env:
      POSTGRES_PASSWORD: postgres
    volumes:
      - /data/postgres:/var/lib/postgresql/data
    options: >-
      --health-cmd pg_isready
      --health-interval 10s
      
steps:
  - name: Prepare database data
    run: |
      sudo mkdir -p /data/postgres
      sudo chmod 777 /data/postgres
      
  - name: Restore database snapshot
    run: |
      # Restore from artifact or cache
      tar -xzf db-snapshot.tar.gz -C /data/postgres
```

### Sharing Files with Services
```yaml
services:
  nginx:
    image: nginx:alpine
    volumes:
      - ${{ github.workspace }}/nginx.conf:/etc/nginx/nginx.conf:ro
      - ${{ github.workspace }}/public:/usr/share/nginx/html:ro
    ports:
      - 80:80
      
steps:
  - uses: actions/checkout@v4
  
  - name: Test with nginx
    run: curl http://localhost/index.html
```

## Advanced Service Patterns

### MongoDB with Initialization
```yaml
services:
  mongo:
    image: mongo:6
    ports:
      - 27017:27017
    env:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
      MONGO_INITDB_DATABASE: testdb
    options: >-
      --health-cmd "mongosh --eval 'db.adminCommand({ ping: 1 })'"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
```

### Elasticsearch Cluster
```yaml
services:
  elasticsearch:
    image: elasticsearch:8.11.0
    ports:
      - 9200:9200
    env:
      discovery.type: single-node
      xpack.security.enabled: false
      ES_JAVA_OPTS: "-Xms512m -Xmx512m"
    options: >-
      --health-cmd "curl -f http://localhost:9200/_cluster/health"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 10
```

### MySQL with Custom Config
```yaml
services:
  mysql:
    image: mysql:8
    ports:
      - 3306:3306
    env:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: testdb
    options: >-
      --health-cmd "mysqladmin ping -h localhost"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
      --tmpfs /var/lib/mysql:rw
```

## Docker Build and Test Patterns

### Build and Test in Pipeline
```yaml
name: Docker CI
on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build image
        run: docker build -t myapp:test .
        
      - name: Run tests in container
        run: |
          docker run --rm \
            --network host \
            -e DATABASE_URL=postgresql://postgres:postgres@localhost:5432/test \
            myapp:test npm test
            
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
```

### Docker Compose Pattern
```yaml
steps:
  - uses: actions/checkout@v4
  
  - name: Start services
    run: docker-compose up -d
    
  - name: Wait for services
    run: |
      timeout 30 bash -c 'until docker-compose ps | grep -q "healthy"; do sleep 1; done'
      
  - name: Run tests
    run: docker-compose run --rm app npm test
    
  - name: Show logs on failure
    if: failure()
    run: docker-compose logs
    
  - name: Cleanup
    if: always()
    run: docker-compose down -v
```

## Integration Testing Patterns

### API Testing with Real Services
```yaml
jobs:
  api-test:
    runs-on: ubuntu-latest
    services:
      api:
        image: myapp:latest
        ports:
          - 3000:3000
        env:
          DATABASE_URL: postgres://postgres:postgres@postgres:5432/api
      
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Wait for API
        run: |
          timeout 30 bash -c 'until curl -f http://localhost:3000/health; do sleep 1; done'
          
      - name: Run API tests
        run: npm run test:api
        env:
          API_URL: http://localhost:3000
```

### End-to-End Testing
```yaml
jobs:
  e2e:
    runs-on: ubuntu-latest
    services:
      webapp:
        image: myapp:latest
        ports:
          - 3000:3000
        options: >-
          --health-cmd "curl -f http://localhost:3000/health"
          --health-interval 10s
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Cypress tests
        uses: cypress-io/github-action@v6
        with:
          wait-on: 'http://localhost:3000'
          config: baseUrl=http://localhost:3000
```

## Custom Docker Networks

### Creating Isolated Networks
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Create custom network
        run: docker network create test-network
        
      - name: Start database
        run: |
          docker run -d \
            --name postgres \
            --network test-network \
            --network-alias db \
            -e POSTGRES_PASSWORD=postgres \
            postgres:15
            
      - name: Start app
        run: |
          docker run -d \
            --name app \
            --network test-network \
            -e DATABASE_URL=postgres://postgres:postgres@db:5432/test \
            myapp:latest
            
      - name: Run tests
        run: |
          docker run --rm \
            --network test-network \
            myapp:test npm test

      - name: Cleanup
        if: always()
        run: |
          docker stop postgres app || true
          docker network rm test-network || true
```

### Bridge Network Configuration
```yaml
services:
  backend:
    image: myapp:backend
    options: >-
      --network-alias backend
      --add-host=external-api:10.0.0.5
      --dns 8.8.8.8
    
  frontend:
    image: myapp:frontend
    options: >-
      --network-alias frontend
      --link backend:api
```

## Multi-Stage Service Testing

### Progressive Service Integration
```yaml
jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test:unit
      
  integration-tests:
    runs-on: ubuntu-latest
    needs: unit-tests
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
    steps:
      - uses: actions/checkout@v4
      - run: npm test:integration
      
  e2e-tests:
    runs-on: ubuntu-latest
    needs: integration-tests
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
      redis:
        image: redis:7
      rabbitmq:
        image: rabbitmq:3
        ports:
          - 5672:5672
          - 15672:15672
    steps:
      - uses: actions/checkout@v4
      - run: npm test:e2e
```

### Service Dependency Chain
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      # Start services in order
      - name: Start database
        run: |
          docker run -d --name postgres \
            -e POSTGRES_PASSWORD=postgres \
            -p 5432:5432 \
            postgres:15
          
          # Wait for database
          timeout 30 bash -c 'until pg_isready -h localhost; do sleep 1; done'
          
      - name: Initialize database
        run: |
          PGPASSWORD=postgres psql -h localhost -U postgres -c "CREATE DATABASE app;"
          PGPASSWORD=postgres psql -h localhost -U postgres -d app < schema.sql
          
      - name: Start cache layer
        run: |
          docker run -d --name redis \
            -p 6379:6379 \
            redis:7 \
            redis-server --requirepass secret
            
      - name: Start application
        run: |
          docker run -d --name app \
            -e DATABASE_URL=postgres://postgres:postgres@host.docker.internal:5432/app \
            -e REDIS_URL=redis://:secret@host.docker.internal:6379 \
            -p 3000:3000 \
            myapp:latest
            
      - name: Run tests
        run: npm test
        env:
          API_URL: http://localhost:3000
```

## Health Check Best Practices

### Comprehensive Health Checks
```yaml
services:
  postgres:
    image: postgres:15
    options: >-
      --health-cmd "pg_isready -U postgres -d postgres"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
      --health-start-period 30s
      
  elasticsearch:
    image: elasticsearch:8.11.0
    options: >-
      --health-cmd "curl -f http://localhost:9200/_cluster/health?wait_for_status=yellow&timeout=5s"
      --health-interval 15s
      --health-timeout 10s
      --health-retries 10
      --health-start-period 60s
      
  kafka:
    image: confluentinc/cp-kafka:latest
    options: >-
      --health-cmd "kafka-topics --bootstrap-server localhost:9092 --list"
      --health-interval 10s
      --health-timeout 10s
      --health-retries 20
      --health-start-period 40s
```

### Custom Health Check Scripts
```yaml
services:
  myapp:
    image: myapp:latest
    volumes:
      - ${{ github.workspace }}/healthcheck.sh:/healthcheck.sh:ro
    options: >-
      --health-cmd "/healthcheck.sh"
      --health-interval 5s
      --health-timeout 3s
      --health-retries 3
```

## Performance Optimization

### Service Container Caching
```yaml
services:
  postgres:
    image: postgres:15
    options: >-
      --health-cmd pg_isready
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
      --shm-size=256mb  # More shared memory
    env:
      POSTGRES_PASSWORD: postgres
      POSTGRES_INITDB_ARGS: "--encoding=UTF8 --data-checksums"
      POSTGRES_HOST_AUTH_METHOD: trust  # Faster for tests
```

### Parallel Service Testing
```yaml
strategy:
  matrix:
    database: [postgres, mysql, mongodb]
    
services:
  database:
    image: ${{ matrix.database }}:latest
    ports:
      - 5432:5432  # Adjust per database
    env:
      POSTGRES_PASSWORD: test
      MYSQL_ROOT_PASSWORD: test
      MONGO_INITDB_ROOT_PASSWORD: test
```

## Debugging Service Containers

### Show Service Logs
```yaml
steps:
  - name: Check service logs
    if: failure()
    run: |
      docker ps -a
      docker logs $(docker ps -aq --filter "name=postgres")
```

### Interactive Debugging
```yaml
- name: Debug services
  if: failure()
  run: |
    # Check connectivity
    nc -zv localhost 5432
    
    # Test service directly
    PGPASSWORD=postgres psql -h localhost -U postgres -c '\l'
    
    # Show network info
    docker network ls
    docker network inspect bridge
```

## Security Patterns

### Least Privilege Services
```yaml
services:
  postgres:
    image: postgres:15
    env:
      POSTGRES_USER: testuser  # Not root
      POSTGRES_PASSWORD: ${{ secrets.TEST_DB_PASSWORD }}
      POSTGRES_DB: testdb
    options: >-
      --read-only
      --tmpfs /var/run/postgresql:rw
      --tmpfs /tmp:rw
```

### Network Isolation
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: node:20
      options: --network-alias app
    
    services:
      database:
        image: postgres:15
        options: --network-alias db
        
    steps:
      - run: |
          # App can reach db
          ping -c 1 db
          # But not external network (if configured)
```

## Common Pitfalls and Solutions

### Pitfall 1: Service Not Ready
```yaml
# Problem: Tests run before database is ready
# Solution: Always use health checks
services:
  postgres:
    options: >-
      --health-cmd pg_isready
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
```

### Pitfall 2: Wrong Hostname
```yaml
# In container job: use service name
DATABASE_URL: postgres://user:pass@postgres:5432/db

# In VM job: use localhost
DATABASE_URL: postgres://user:pass@localhost:5432/db
```

### Pitfall 3: Port Conflicts
```yaml
# Use dynamic ports when possible
services:
  postgres:
    ports:
      - 5432  # Random host port
      
steps:
  - id: get-port
    run: |
      PORT=$(docker port $(docker ps -q --filter ancestor=postgres:15) 5432 | cut -d: -f2)
      echo "port=$PORT" >> $GITHUB_OUTPUT
```

## The Complete Testing Stack

```yaml
name: Full Stack Testing
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
      
      redis:
        image: redis:7
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
      
      localstack:
        image: localstack/localstack:3.0
        env:
          SERVICES: s3,sqs
        ports:
          - 4566:4566
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup
        run: |
          npm ci
          npm run db:migrate
          
      - name: Test
        run: npm test
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test
          REDIS_URL: redis://localhost:6379
          AWS_ENDPOINT: http://localhost:4566
          
      - name: Integration tests
        run: npm run test:integration
```

## Container Jobs vs Runner Jobs: Complete Reference

### Container Job Networking
```yaml
# Job runs INSIDE a container
jobs:
  test:
    runs-on: ubuntu-latest
    container: 
      image: node:20
      options: --network-alias myapp
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        # NO PORT MAPPING NEEDED!
      
      redis:
        image: redis:7
        # NO PORT MAPPING NEEDED!
    
    steps:
      - name: Test connections
        run: |
          # Use service names directly
          ping -c 1 postgres  # Works!
          ping -c 1 redis     # Works!
          
          # Connection strings use service names
          DATABASE_URL=postgres://postgres:postgres@postgres:5432/db
          REDIS_URL=redis://redis:6379
```

### Runner Job Networking
```yaml
# Job runs DIRECTLY on runner
jobs:
  test:
    runs-on: ubuntu-latest
    # No container specified - runs on VM
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432  # PORT MAPPING REQUIRED!
      
      redis:
        image: redis:7
        ports:
          - 6379:6379  # PORT MAPPING REQUIRED!
    
    steps:
      - name: Test connections
        run: |
          # Must use localhost
          ping -c 1 postgres  # FAILS!
          ping -c 1 localhost # Works!
          
          # Connection strings use localhost
          DATABASE_URL=postgres://postgres:postgres@localhost:5432/db
          REDIS_URL=redis://localhost:6379
```

### The Key Differences

| Aspect | Container Job | Runner Job |
|--------|---------------|------------|
| Hostname | Service name (e.g., `postgres`) | `localhost` or `127.0.0.1` |
| Port mapping | Not needed | Required (`ports:`) |
| Network | Shared Docker network | Host network |
| Performance | Slightly slower startup | Faster startup |
| Isolation | Better isolation | Less isolation |

### When to Use Each

**Use Container Jobs When:**
- You need a specific runtime environment
- You want consistent behavior across different runners
- You're testing containerized applications
- You need multiple services to communicate

**Use Runner Jobs When:**
- You need maximum performance
- You're using GitHub-hosted runners efficiently
- You need to access runner-specific tools
- You're running simple integration tests

### Mixed Mode: Container Actions in Runner Jobs
```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    # Job runs on runner
    
    services:
      postgres:
        image: postgres:15
        ports:
          - 5432:5432
    
    steps:
      # This step runs in a container!
      - uses: docker://node:20
        with:
          args: npm test
        env:
          # Still use localhost because JOB is on runner
          DATABASE_URL: postgres://postgres:postgres@localhost:5432/db
```

Services make your tests real. Use them liberally. Your production environment will thank you.