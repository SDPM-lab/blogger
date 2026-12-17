# Blogger

A blog management project based on the CodeIgniter 4 PHP framework. It provides member sign-up / sign-in and a to-do list (web pages and a REST API), and it is used as lab material for Docker, unit testing and Jenkins CI/CD.

> **Status:** the last commit on `main` is from 2024-05-27; the `dev` branch has later work (ORM changes and a PHP CI workflow) up to 2024-07-29 that was not merged into `main`. The repository is not actively maintained.

## Tech Stack

- PHP 8.1 in the `webdevops/php-nginx-dev:8.1` image, CodeIgniter 4 (`codeigniter4/framework`), `monken/tablesigniter`
- MySQL 5.7 (application database and a separate test database)
- Redis (CodeIgniter cache handler)
- PHPUnit 9 for tests

## How to Run

### Prerequisites
1. Docker and Docker Compose

`docker-compose.yml` starts four containers:

| Service | Image | Port on host |
| --- | --- | --- |
| `blogger_service` | `webdevops/php-nginx-dev:8.1` (serves `./app/public`) | `8080` |
| `blogger_DB` | `mysql:5.7` (database `blogger`) | `3306` |
| `blogger_test_DB` | `mysql:5.7` (database `blogger`, used by tests) | `3307` |
| `blogger_redis` | `redis:latest` | `6379` |

### 1. Start the development environment
```bash
docker-compose up -d
```

### 2. Install the dependency packages with Composer
```bash
docker-compose exec blogger_service composer install
```

### 3. Create the `.env` file
Copy `app/env` to `app/.env`. The committed `env` file already points the `default` database group at `blogger_DB` and the `tests` group at `blogger_test_DB`; change the values if your setup differs.
```bash
cp app/env app/.env
```

### 4. Database migration
```bash
docker-compose exec blogger_service php spark migrate
```

### 5. Seed the default data
```bash
docker-compose exec blogger_service php spark db:seed MemberAndTodoConstructionCaller
docker-compose exec blogger_service php spark db:seed MemberAndTodoV1ExtendCaller
```
`MemberAndTodoConstructionCaller` seeds the members and to-do lists; `MemberAndTodoV1ExtendCaller` fills the columns added by the later migrations (gender, nickname, category, begin/end time).

### 6. Enjoy
Visit `http://localhost:8080/`

## Routes

Web pages:

| Path | Page |
| --- | --- |
| `/`, `/signIn` | Sign-in page |
| `/signUp` | Sign-up page |
| `/todoList` | To-do list (requires sign-in) |

REST API (`app/app/Config/Routes.php`):

| Method | Path | Action |
| --- | --- | --- |
| `POST` | `/api/v1/user` | Sign up |
| `POST` | `/api/v1/user/login` | Sign in |
| `GET` | `/api/v1/user/logout` | Sign out |
| `GET` / `POST` | `/api/v1/todo` | List / create to-dos (requires sign-in) |
| `GET` / `PUT` / `DELETE` | `/api/v1/todo/{id}` | Show / update / delete a to-do (requires sign-in) |

A Postman collection is available at `app/tests/Codeigniter4-example-code.postman_collection.json`.

## Execute the unit tests

PHPUnit is already listed in `require-dev`, so `composer install` installs it.

```bash
docker-compose exec blogger_service ./vendor/bin/phpunit
```

The API tests are in `app/tests/Api/V1/` (`MembersTest.php`, `TodoListsTest.php`) and run against the `tests` database group (`blogger_test_DB`).

## CI/CD Lab Files

| File | Purpose |
| --- | --- |
| `Jenkinsfile` | Builds the application image, pushes it to Docker Hub and starts the container |
| `Jenkinsfile-Lab2`, `Jenkinsfile-Lab3` | Lab exercises: build and start the container; Lab3 also pushes the image to Docker Hub |
| `Jenkinsfile_allinone` | Full pipeline: start containers, install dependencies, copy `.env`, migrate, seed and run unit tests |
| `Jenkinsfile-demo` | Outline of the same stages; each stage only prints a message |
| `demo_jenkinsfile` | Annotated template for writing your own pipeline |
| `docker-compose-allinone.yml` | Older compose file with `ci4_service` / `ci4_DB` / `ci4_test_DB` service names and no Redis; `Jenkinsfile_allinone` still uses these service names but runs the default `docker-compose.yml` |
| `Dockerfile` | Copies `./app` into the `webdevops/php-nginx-dev:8.1` image |
| `.github/workflows/main.yml` | Triggers a Jenkins job on every push |
| `fork workshop/` | Text files added by participants during a fork/PR workshop |

## Project Layout

```
├── app/                    # CodeIgniter 4 application
│   ├── app/
│   │   ├── Controllers/    # Api/V1 (Members, Todo) and RenderView/V1 (pages)
│   │   ├── Models/V1/      # MembersModel, TodoListsModel
│   │   ├── Database/       # Migrations and Seeds
│   │   └── Config/         # Routes, Cache (Redis), ...
│   ├── public/             # Web root
│   ├── tests/              # PHPUnit tests and Postman collection
│   ├── env                 # Template for .env
│   └── composer.json
├── docker-compose.yml
├── docker-compose-allinone.yml
├── Dockerfile
└── Jenkinsfile*            # Jenkins pipeline labs
```

## License

The CodeIgniter application skeleton in `app/` is distributed under the MIT License (`app/LICENSE`).
