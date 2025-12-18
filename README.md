# Docker Node.js + MySQL Template

A reusable template for building **Node.js + Express + TypeScript APIs** with **MySQL**, **Prisma**, **JWT authentication**, and **Swagger documentation**. Fully Dockerized for easy local development.

---

## Features

- Node.js + Express + TypeScript setup
- MySQL database container
- Prisma ORM with type-safe queries
- JWT authentication ready
- Swagger docs ready at `/docs`
- Fully Dockerized with `docker-compose`
- Environment variables managed via `.env`

---

## Project Structure

```
docker-node-mysql-template/
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── src/
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   ├── middlewares/
│   ├── validations/
│   ├── utils/
│   ├── config/
│   ├── docs/
│   ├── app.ts
│   └── server.ts
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── package.json
├── tsconfig.json
└── README.md
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/docker-node-mysql-template.git my-project
cd my-project
```

---

### 2. Configure Environment Variables

Copy the example file:

```bash
cp .env.example .env
```

Edit `.env` to update **database credentials, JWT secret, and server port**:

```env
# Database configuration
MYSQL_ROOT_PASSWORD=rootpassword
MYSQL_DATABASE=task_manager
MYSQL_USER=user
MYSQL_PASSWORD=password

# Node.js configuration
DATABASE_URL="mysql://user:password@db:3306/task_manager"
JWT_SECRET="supersecret"
PORT=3000
```

> **Important:** Do not commit your `.env` file to Git.

---

### 3. Create Docker Network (Optional but Recommended)

```bash
docker network create task-network
```

> Ensures Node.js and MySQL containers can communicate via service name `db`.

---

### 4. Run Docker Containers

```bash
docker-compose up --build
```

- MySQL container will run and be accessible at `localhost:3306`
- Node.js API will run at `http://localhost:3000`
- Swagger docs available at `http://localhost:3000/docs`

---

### 5. Prisma Setup

Run migrations (first time only or after schema changes):

```bash
docker exec -it task-api npx prisma migrate dev
```

Generate Prisma client (if needed):

```bash
docker exec -it task-api npx prisma generate
```

---

### 6. Testing API

- Register user: `POST /users/register`
- Login: `POST /users/login`
- Access protected endpoints (e.g., tasks) using **JWT Bearer token**

Use **Swagger** at `/docs` or **Postman** to test requests.

---

### 7. Stop Containers

```bash
docker-compose down
```

> Add `-v` to remove volumes if you want to reset the database:

```bash
docker-compose down -v
```

---

### 8. Reusing for New Projects

1. Clone template repository
2. Copy `.env.example` → `.env`
3. Update project-specific **database name, ports, and secrets**
4. Add your Node.js source code in `src/`
5. Run `docker-compose up --build`

---

### 9. Notes / Tips

- Keep `.env` out of Git; commit `.env.example` instead
- Use a Docker network to allow containers to communicate; service name `db` as host
- Prisma raw queries are supported via `prisma.$queryRaw`
- For production, consider **Ansible / CI/CD pipelines** for automation
- Always run `docker network inspect task-network` to verify network connectivity if containers fail to communicate

