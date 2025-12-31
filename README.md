# OCR-gateway-application

The OCR Gateway Application is a full-stack, microservice-based system for uploading and processing documents (PDFs/images), performing OCR, and managing review and confirmation workflows. It is designed to deliver a seamless and reliable OCR experience at scale.

**Backend** : FastAPI (Python APIs), JWT-based authentication, MongoDB (database), MinIO (object storage), OCR processing service, Docker (containerization)

**Frontend**: Next.js (UI framework), Axios (HTTP requests), TanStack/React Query (server-state management & caching)

## Application features

### Authentication
https://github.com/user-attachments/assets/be6f9400-b466-4231-88c5-4133b6ed139d
- Secure login and authentication using JWT with FAST API
- Role- and user-based access to documents and folders

### Dashboard
https://github.com/user-attachments/assets/332d5971-29a6-476f-88fa-2d3daca6e7c5

Once signed in, users can:
- Create and manage folders
- Upload new documents to trigger OCR processing
- View all documents in a structured table, including:
  - Upload & processing time
  - OCR status
  - Review/confirmation status

From the dashboard, users can open a document, review OCR output, download files, delete items, or access the OCR interface.

### Document OCR Interface
https://github.com/user-attachments/assets/0100d8a3-4daf-4b8d-9092-896c97e2da8d

OCR is triggered after upload and returns results per page. Users can:
- Click pages to view detected text
- See text grouped into highlighted regions
- Edit extracted text inline
- Compare original vs edited OCR output
- Confirm results for saving and future improvement

Documents can be exported as DOCX

### Documents Review
https://github.com/user-attachments/assets/7d183888-362d-4c51-ade3-70128f8711d4

Once OCR results are confirmed, the document is automatically moved into a Confirmed section. This creates a clear and intuitive review workflow.

## Tech stacks and Architecture
<img width="1998" height="1514" alt="ocr gateway" src="https://github.com/user-attachments/assets/f2566d40-2d86-4c4c-960b-ddb69f46d8ae" />

<img width="876" height="637" alt="data modelling" src="https://github.com/user-attachments/assets/596cb406-31ae-433c-afa0-21e59535a11e" />

## My Learning
### JWT Authentication
JWT (JSON Web Token) is used to securely transmit identity data between the client and server.

<img width="1033" height="426" alt="JWT" src="https://github.com/user-attachments/assets/560ba877-b8b0-40d2-90a5-35a1cb0235bf" />

### Object Storage with MinIO
MinIO is an open-source, self-hosted object storage solution compatible with AWS S3 APIs.

Why MinIO?
- Open source object storage service based on AWS S3
- Fast object operations
- Fine-grained data privacy controls (signed URLs, private/public buckets, etc.)
- Supports all file formats (PDF, JSON, images, video…)
- Prevents performance issues from saving large files directly to disk
  
This makes it ideal for high-volume OCR workloads.

### Docker
Docker is used to containerize the application and all supporting services.
- **Dockerfile** — defines what runs inside a container
- **docker-compose.yml** — defines how services connect (API, OCR service, MinIO, DB)

Benefits:
- Reproducible deployments
- Shared isolated network
- Port conflicts avoided via named networks
- Easy migration to new environments

### React Query/ Tanstack

React Query manages server-state, caching, and async tasks.

Key benefits:
- Automatic caching by key
- Smart refetching when data becomes stale
- Built-in loading & error states
- Reduces unnecessary network calls

Example use cases in this app:
- Folder & document lists
- Auto-refresh after delete/update
- UI updates immediately after successful server actions

### Axios – HTTP Client

Axios simplifies request handling vs fetch() by providing:
- Automatic JSON parsing
- Cleaner error handling
- Request & response interceptors
- TypeScript support
  
Used throughout the frontend for API communication.

# Summary
This application combines microservices, OCR processing, object storage, and modern frontend tooling to deliver a scalable, production-ready OCR workflow. Through building it, I deepened my understanding of:
- Distributed backend design
- Secure authentication
- Object storage patterns
- Containerization
- Real-world state management with React Query

