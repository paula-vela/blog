# Blog Project

A Go-based blog application built with the Base framework.

## Project Functionality

This project implements a blog system with the following features:

- **Posts Module**: Create, read, update, and delete blog posts
- **Post Management**: Full CRUD operations for managing blog content
- **RESTful API**: API endpoints for post operations
- **Database Integration**: GORM-based database operations
- **Event System**: Event-driven architecture for post lifecycle events
- **Structured Logging**: Comprehensive logging throughout the application

## Getting Started

### Prerequisites

- Go 1.16 or higher
- PostgreSQL (or configured database)

### Running the Application

```bash
# Start the development server
base start
```

The API will be available at `http://localhost:8100`

### Configuration

Configure your environment using the `.env` file:

```bash
SERVER_ADDRESS=:8100
JWT_SECRET=your_jwt_secret
API_KEY=your_api_key

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=blog
DB_USER=postgres
DB_PASSWORD=postgres

# Storage
STORAGE_DRIVER=local
STORAGE_PATH=storage

# Email
MAIL_DRIVER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=username
MAIL_PASSWORD=password
```

## Project Structure

```
.
├── app/
│   ├── models/
│   │   └── post.go       # Post model
│   ├── posts/            # Post module
│   │   ├── controller.go # HTTP handlers
│   │   ├── service.go    # Business logic
│   │   ├── module.go     # Module registration
│   │   └── validation.go # Validation rules
│   └── init.go           # Module initialization
├── core/                 # Framework core
├── storage/              # File storage directory
├── .env                  # Environment configuration
└── main.go              # Application entry point
```

## API Endpoints

The blog API provides the following endpoints:

- `GET /posts` - List all posts
- `GET /posts/:id` - Get a specific post
- `POST /posts` - Create a new post
- `PUT /posts/:id` - Update a post
- `DELETE /posts/:id` - Delete a post

## Documentation

For detailed documentation, see [docs.md](docs.md)