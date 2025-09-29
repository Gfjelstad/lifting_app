## Prerequisites

- Go 1.21 or higher
- Node.js (for Tailwind CSS)
- Git

## Quick Start

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd lifting_app
```

### 2. Install Go Dependencies

```bash
go mod download
```

### 3. Set Up Tailwind CSS

Download the Tailwind standalone CLI:

```bash
# Windows
curl -sLO https://github.com/tailwindlabs/tailwindcss/releases/download/v3.4.1/tailwindcss-windows-x64.exe
mv tailwindcss-windows-x64.exe tailwindcss.exe

# macOS (ARM)
curl -sLO https://github.com/tailwindlabs/tailwindcss/releases/download/v3.4.1/tailwindcss-macos-arm64
chmod +x tailwindcss-macos-arm64
mv tailwindcss-macos-arm64 tailwindcss

# Linux
curl -sLO https://github.com/tailwindlabs/tailwindcss/releases/download/v3.4.1/tailwindcss-linux-x64
chmod +x tailwindcss-linux-x64
mv tailwindcss-linux-x64 tailwindcss
```

Build the CSS:

```bash
# Windows
./tailwindcss.exe -i ./web/static/css/input.css -o ./web/static/css/output.css

# macOS/Linux
./tailwindcss -i ./web/static/css/input.css -o ./web/static/css/output.css
```

### 4. Run the Application

```bash
go run cmd/server/main.go
```

Visit http://localhost:8080 in your browser!

## Development Mode with Hot Reloading

For the best development experience with automatic reloading:

### Install Air (Go hot reload)

```bash
go install github.com/air-verse/air@latest
```

### Start Development

Open two terminal windows:

**Terminal 1 - Go app:**

```bash
air
```

**Terminal 2 - Tailwind CSS:**

```bash
# Windows
./tailwindcss.exe -i ./web/static/css/input.css -o ./web/static/css/output.css --watch

# macOS/Linux
./tailwindcss -i ./web/static/css/input.css -o ./web/static/css/output.css --watch
```

Now any changes to `.go` files or `.html` templates will automatically reload!

## API Endpoints

- `GET /` - Home page
- `GET /api/health` - Health check endpoint
- `GET /users` - List all users (JSON)
- `GET /users/{id}` - Get specific user (JSON)
- `POST /users` - Create new user (JSON)

### Example API Usage

```bash
# Get all users
curl http://localhost:8080/users

# Create a new user
curl -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com"}'

# Get health status
curl http://localhost:8080/api/health
```

## Project Structure

```
.
├── cmd/
│   └── server/
│       └── main.go           # Application entry point
├── internal/
│   ├── config/              # Configuration management
│   ├── database/            # Database setup and migrations
│   ├── handlers/            # HTTP request handlers
│   ├── logging/             # Logging configuration
│   └── middleware/          # HTTP middleware
├── web/
│   ├── static/
│   │   ├── css/
│   │   │   ├── input.css    # Tailwind input
│   │   │   └── output.css   # Generated CSS (gitignored)
│   │   └── js/
│   └── templates/           # HTML templates
│       ├── layout.html
│       └── home.html
├── data/                    # SQLite database (gitignored)
├── logs/                    # Log files (gitignored)
├── go.mod
├── go.sum
├── tailwind.config.js
└── .air.toml               # Air configuration
```

## Configuration

The application can be configured using environment variables or a `.env` file:

```env
PORT=8080
DB_PATH=./data/app.db
LOG_LEVEL=info
APP_ENV=development
```

## Docker Deployment

Build and run with Docker:

```bash
docker-compose up -d
```

View logs:

```bash
docker-compose logs -f
```

Stop the application:

```bash
docker-compose down
```

## Troubleshooting

### Tailwind CSS not generating classes

Make sure your HTML template files exist in `web/templates/` and rebuild:

```bash
./tailwindcss.exe -i ./web/static/css/input.css -o ./web/static/css/output.css
```

### Database errors

The application will automatically create the database and tables on first run. If you encounter issues, delete the `data/` directory and restart.

### Port already in use

Change the port in your `.env` file or set the `PORT` environment variable:

```bash
PORT=8081 go run cmd/server/main.go
```

## License

MIT
