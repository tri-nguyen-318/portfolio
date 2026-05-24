# Portfolio Backend

A NestJS-based backend service for the portfolio application.

## Getting Started

### Prerequisites

- Node.js 18+
- Docker (for containerization)
- GCP Account with Cloud Run enabled

### Installation

```bash
# Install dependencies
npm install

# Create .env file from example
cp .env.example .env
```

### Development

```bash
# Run in development mode (with watch)
npm run start:dev

# Run in debug mode
npm run start:debug
```

### Production

```bash
# Build the application
npm run build

# Run production build
npm run start:prod
```

### Testing

```bash
# Run unit tests
npm run test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:cov

# Run e2e tests
npm run test:e2e
```

### Linting

```bash
# Run ESLint
npm run lint

# Format code with Prettier
npm run format
```

## Docker

### Build and Run Locally

```bash
# Build image
docker build -t portfolio-backend .

# Run container
docker run -p 3000:3000 portfolio-backend
```

## Google Cloud Run Deployment

### Prerequisites

1. **Set up GCP Project**
   ```bash
   gcloud projects create portfolio-backend
   gcloud config set project portfolio-backend
   ```

2. **Enable Required APIs**
   ```bash
   gcloud services enable \
     container.googleapis.com \
     cloudrun.googleapis.com \
     artifactregistry.googleapis.com
   ```

3. **Create Service Account**
   ```bash
   gcloud iam service-accounts create github-actions \
     --display-name="GitHub Actions"
   
   gcloud projects add-iam-policy-binding portfolio-backend \
     --member="serviceAccount:github-actions@portfolio-backend.iam.gserviceaccount.com" \
     --role="roles/run.admin"
   
   gcloud projects add-iam-policy-binding portfolio-backend \
     --member="serviceAccount:github-actions@portfolio-backend.iam.gserviceaccount.com" \
     --role="roles/storage.admin"
   ```

4. **Set up Workload Identity Federation (Recommended)**
   
   This allows GitHub Actions to authenticate without storing credentials:
   
   ```bash
   # Enable Workload Identity Federation
   gcloud iam workload-identity-pools create github \
     --project=portfolio-backend \
     --location=global \
     --display-name="GitHub"
   
   gcloud iam workload-identity-pools providers create-oidc github \
     --project=portfolio-backend \
     --location=global \
     --workload-identity-pool=github \
     --display-name="GitHub Provider" \
     --attribute-mapping="google.subject=assertion.sub,attribute.actor=assertion.actor,attribute.repository=assertion.repository" \
     --issuer-uri="https://token.actions.githubusercontent.com"
   
   # Create service account
   gcloud iam service-accounts create github-actions \
     --display-name="GitHub Actions Service Account"
   
   # Grant necessary roles
   gcloud projects add-iam-policy-binding portfolio-backend \
     --member="serviceAccount:github-actions@portfolio-backend.iam.gserviceaccount.com" \
     --role="roles/run.admin"
   
   gcloud projects add-iam-policy-binding portfolio-backend \
     --member="serviceAccount:github-actions@portfolio-backend.iam.gserviceaccount.com" \
     --role="roles/storage.admin"
   
   # Get the provider resource name
   gcloud iam workload-identity-pools providers describe github \
     --project=portfolio-backend \
     --location=global \
     --workload-identity-pool=github \
     --format='value(name)'
   ```

### GitHub Secrets Setup

Add the following secrets to your GitHub repository:

1. **GCP_PROJECT_ID**: Your Google Cloud Project ID
2. **WIF_PROVIDER**: Workload Identity Provider resource name (from above)
3. **WIF_SERVICE_ACCOUNT**: `github-actions@portfolio-backend.iam.gserviceaccount.com`

### Deployment

The application will automatically deploy to Google Cloud Run when:
- Code is pushed to the `main` branch
- Changes are made to `backend/**` directory
- Workflow file is updated

You can also manually trigger the workflow from the GitHub Actions tab.

## API Endpoints

- `GET /` - Returns a greeting message
- `GET /health` - Returns application health status

## Environment Variables

- `PORT` - Server port (default: 3000)
- `NODE_ENV` - Environment (development/production)

## Architecture

```
src/
├── main.ts              # Application entry point
├── app.module.ts        # Root module
├── app.controller.ts    # HTTP controllers
└── app.service.ts       # Business logic
```

## License

UNLICENSED
