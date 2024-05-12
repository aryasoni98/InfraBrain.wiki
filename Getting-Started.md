## Getting Started
Discover all available npm commands to manage your project.

### Development
To work on the application locally:
```
npm run dev
```

### Build
Create an optimized build for production:
```
npm run build
```

### Run
Launch your application on a server:
```
npm run start
```

### Docker Commands
For container management, use these Docker Compose commands:

**Start Staging Environment:**
Builds and runs the development setup:
```
docker-compose up app-stage
```

**Start Production Environment:**
Builds and runs the production setup:
```
docker-compose up app-prod
```

**Run All Services:**
To start both environments simultaneously or in detached mode (`-d`):
```
docker-compose up
docker-compose up -d  # For detached mode
```

These instructions ensure clarity and completeness for managing project environments.