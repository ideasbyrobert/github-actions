# Containers and Services: Testing with Real Dependencies

## The Core Truth
Your app doesn't run in isolation. It needs databases, caches, message queues. GitHub Actions lets you run these services right in your workflow. No mocking. Real testing.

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

Services make your tests real. Use them liberally. Your production environment will thank you.