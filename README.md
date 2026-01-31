# Temperature Converter Application

A modern, distributed temperature conversion application built with **Go (gRPC)** backend and **Flutter** web frontend, designed for deployment on Google Kubernetes Engine (GKE).

## 🌟 Features

- **Bidirectional Conversion**: Convert between Celsius and Fahrenheit
- **Modern Architecture**: gRPC microservice backend with REST gateway
- **Beautiful UI**: Responsive Flutter web application with smooth animations
- **Production Ready**: Docker containerized, Kubernetes orchestrated
- **API Documentation**: Swagger/OpenAPI documentation
- **Health Checks**: Built-in health monitoring for reliability

## 🏗️ Architecture

```
┌─────────────────┐
│  Flutter Web    │
│   (Frontend)    │
│   Port: 80      │
└────────┬────────┘
         │ HTTP/REST
         ▼
┌─────────────────┐
│  gRPC-Gateway   │
│   Port: 8080    │
└────────┬────────┘
         │ gRPC
         ▼
┌─────────────────┐
│  gRPC Server    │
│   Port: 8081    │
│  (Backend)      │
└─────────────────┘
```

### Components

- **Backend**: Go-based gRPC service with REST gateway for HTTP compatibility
- **Frontend**: Flutter web application served via Nginx
- **Protocol**: gRPC for internal communication, REST for frontend
- **Deployment**: Kubernetes for orchestration and scaling

## 📋 Prerequisites

### Local Development
- **Docker** and **Docker Compose**
- **Go** 1.24+ (for local backend development)
- **Flutter** SDK (for local frontend development)

### Cloud Deployment
- **Google Cloud SDK (gcloud)** installed and configured
- **kubectl** installed
- **Docker** installed
- **Google Cloud Project** with billing enabled
- **GKE API** enabled

## 🚀 Quick Start

### Local Development with Docker Compose

1. **Clone the repository** (if applicable):
   ```bash
   cd distributed_systems
   ```

2. **Start the services**:
   ```bash
   docker-compose up --build
   ```

3. **Access the application**:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:8080
   - Swagger Docs: http://localhost:8080/swagger/index.html

4. **Stop the services**:
   ```bash
   docker-compose down
   ```

### Local Development (Without Docker)

#### Backend

```bash
cd backend

# Install dependencies
go mod download

# Generate gRPC code (if proto file changed)
protoc --go_out=. --go-grpc_out=. --grpc-gateway_out=. temperature.proto

# Run the server
go run main.go
```

#### Frontend

```bash
cd temperature_converter_flutter

# Install dependencies
flutter pub get

# Run in development mode
flutter run -d chrome

# Build for web
flutter build web
```

## 📡 API Documentation

### REST Endpoints

The backend exposes REST endpoints via gRPC-Gateway:

#### Convert Celsius to Fahrenheit
```http
POST /api/v1/convert/celsius
Content-Type: application/json

{
  "celsius": 25.0
}
```

**Response:**
```json
{
  "celsius": 25.0,
  "fahrenheit": 77.0
}
```

#### Convert Fahrenheit to Celsius
```http
POST /api/v1/convert/fahrenheit
Content-Type: application/json

{
  "fahrenheit": 77.0
}
```

**Response:**
```json
{
  "celsius": 25.0,
  "fahrenheit": 77.0
}
```

### gRPC Service

The backend also exposes a gRPC service on port 8081:

```protobuf
service TemperatureConverter {
  rpc ConvertCelsiusToFahrenheit(CelsiusRequest) returns (TemperatureResponse);
  rpc ConvertFahrenheitToCelsius(FahrenheitRequest) returns (TemperatureResponse);
}
```

### Swagger Documentation

Access interactive API documentation at:
- Local: http://localhost:8080/swagger/index.html
- Production: http://YOUR_BACKEND_IP:8080/swagger/index.html

## ☁️ Deployment to Google Kubernetes Engine

### Quick Deployment

1. **Set up your GCP project**:
   ```bash
   export PROJECT_ID=your-project-id
   export REGION=us-central1
   
   gcloud config set project $PROJECT_ID
   gcloud services enable container.googleapis.com
   gcloud services enable containerregistry.googleapis.com
   ```

2. **Deploy using the automated script**:
   ```bash
   cd k8s
   ./deploy.sh
   ```

3. **Get the frontend IP**:
   ```bash
   kubectl get service temperature-converter-frontend -n temperature-converter
   ```

### Manual Deployment

For detailed step-by-step instructions, see:
- [k8s/README.md](k8s/README.md) - Comprehensive deployment guide
- [k8s/QUICKSTART.md](k8s/QUICKSTART.md) - Quick reference
- [DEPLOY_TO_GCP.md](DEPLOY_TO_GCP.md) - GCP setup guide

### Deployment Scripts

- `k8s/deploy.sh` - Full deployment automation
- `k8s/rebuild-images.sh` - Rebuild and push Docker images
- `k8s/update-frontend-api.sh` - Update frontend API URL
- `k8s/cleanup.sh` - Clean up all resources

## 📁 Project Structure

```
distributed_systems/
├── backend/                    # Go gRPC backend
│   ├── main.go                # Main server code
│   ├── temperature.proto      # gRPC service definition
│   ├── pb/                    # Generated protobuf code
│   ├── docs/                  # Swagger documentation
│   ├── Dockerfile             # Backend container image
│   └── go.mod                 # Go dependencies
│
├── temperature_converter_flutter/  # Flutter frontend
│   ├── lib/
│   │   └── main.dart          # Main Flutter app
│   ├── web/                   # Web assets
│   ├── pubspec.yaml           # Flutter dependencies
│   └── Dockerfile             # Frontend container image
│
├── k8s/                       # Kubernetes manifests
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml
│   ├── backend-service-lb.yaml
│   ├── frontend-deployment.yaml
│   ├── frontend-service.yaml
│   ├── ingress.yaml
│   ├── namespace.yaml
│   └── deploy.sh              # Deployment script
│
├── docker-compose.yaml        # Local development orchestration
└── README.md                  # This file
```

## 🔧 Configuration

### Environment Variables

#### Backend
- `PORT`: Server port (default: 8080 for REST, 8081 for gRPC)

#### Frontend
- `API_URL`: Backend API URL (set during Docker build)

### Docker Compose

The `docker-compose.yaml` file orchestrates both services locally:
- Backend service on port 8080
- Frontend service on port 3000
- Shared bridge network for communication

## 🐛 Troubleshooting

### Common Issues

#### 1. Button Not Appearing
- **Solution**: Ensure the text field has a default value (should be "0")
- The button is always visible and enabled when a value is present

#### 2. CORS Errors
- **Solution**: Backend includes CORS headers. Verify `Access-Control-Allow-Origin: *` is set
- See [FIX_CORS.md](FIX_CORS.md) for details

#### 3. GKE Authentication Issues
- **Solution**: Install `gke-gcloud-auth-plugin`
  ```bash
  gcloud components install gke-gcloud-auth-plugin
  ```
- See [FIX_GKE_AUTH.md](FIX_GKE_AUTH.md) for details

#### 4. Architecture Mismatch (exec format error)
- **Solution**: Build Docker images for `linux/amd64`:
  ```bash
  docker build --platform linux/amd64 -t image:tag .
  ```

#### 5. Pods Not Starting
- **Solution**: Check cluster resources and node capacity
  ```bash
  kubectl describe pod <pod-name> -n temperature-converter
  ```

### Debugging Commands

```bash
# Check pod status
kubectl get pods -n temperature-converter

# View pod logs
kubectl logs <pod-name> -n temperature-converter

# Describe pod for events
kubectl describe pod <pod-name> -n temperature-converter

# Check services
kubectl get services -n temperature-converter

# Check deployments
kubectl get deployments -n temperature-converter
```

## 📚 Additional Documentation

- [GRPC_MIGRATION.md](GRPC_MIGRATION.md) - Details on gRPC implementation
- [FLUTTER_MIGRATION.md](FLUTTER_MIGRATION.md) - Flutter frontend migration notes
- [FLUTTER_SETUP.md](FLUTTER_SETUP.md) - Flutter setup guide
- [k8s/README.md](k8s/README.md) - Detailed Kubernetes deployment guide

## 🧪 Testing

### Backend Testing
```bash
cd backend
go test ./...
```

### API Testing with curl
```bash
# Convert Celsius to Fahrenheit
curl -X POST http://localhost:8080/api/v1/convert/celsius \
  -H "Content-Type: application/json" \
  -d '{"celsius": 25.0}'

# Convert Fahrenheit to Celsius
curl -X POST http://localhost:8080/api/v1/convert/fahrenheit \
  -H "Content-Type: application/json" \
  -d '{"fahrenheit": 77.0}'
```

## 🔒 Security Considerations

- CORS is configured to allow all origins (`*`) - restrict in production
- No authentication/authorization implemented - add for production use
- Health checks are exposed - consider restricting access
- Use HTTPS in production (see `k8s/managed-certificate.yaml`)

## 📝 License

This project is provided as-is for educational and demonstration purposes.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For issues and questions:
1. Check the troubleshooting section above
2. Review the additional documentation files
3. Check Kubernetes pod logs for errors
4. Verify Docker images are built for the correct platform

---

**Built with ❤️ using Go, Flutter, Docker, and Kubernetes**

