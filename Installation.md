## Frontend

Project Setup

```sh
yarn
```

Add environment variables
Create a .env file in ./web and add this default variables

```sh
VITE_APP_ENV=development
VITE_BASE_URL=http://127.0.0.1:8000/
```

Compile and Hot-Reload for Development

```sh
yarn dev
```

Type-Check, Compile and Minify for Production

```sh
yarn build
```

Run Unit Tests with Vitest

```sh
yarn test:unit
```

Lint with ESLint
```sh
yarn lint
```

## Backend

Create virtual environment

```bash
  virtualenv env --python=python3 --copies
```

Get into your created virtual environment - Windows

```bash
  env\Scripts\activate
```

Get into your created virtual environment - Mac / Ubuntu

```bash
  source env/bin/activate
```

Install all packages from requirements.txt

```bash
  pip install -r requirements.txt
```

Make migrations

```bash
  python manage.py makemigrations
```

Migrate the migrations

```bash
  python manage.py migrate
```

Create superuser

```bash
  python manage.py createsuperuser
```

Run the django rest framework

```bash
  python manage.py runserver
```

