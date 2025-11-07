# acemyx-backend

This repository contains the backend components for the Acemyx system. It includes the PHP code and data directories required to power the Moodle-based application used by our company. The purpose of this repo is to keep backend code separate and maintainable.

## Features

- PHP-based backend to serve the Acemyx learning platform.
- Organized directory structure:
  - `html/` – contains the PHP application code and views.
  - `moodledata/` – holds data files required by Moodle (should not be served publicly).
- `.gitignore` – ensures that unwanted files (e.g. vendor packages or sensitive files) are not committed.

## Getting Started

To set up the project locally:

1. **Clone the repository**  
   ```bash
   git clone https://github.com/Acemyxs/acemyx-backend.git
   cd acemyx-backend
   ```

2. **Install dependencies**  
   Since this is a PHP project, you will need a web server and PHP installed (for example Apache or Nginx). If the project uses Composer, install dependencies with:  
   ```bash
   composer install
   ```

3. **Environment configuration**  
   Copy the example environment file to a real `.env` file and set the required values:  
   ```bash
   cp .env.example .env
   ```
   Then edit `.env` to add your database connection details and any API keys. Do not commit this file to version control.

4. **Run the application**  
   Point your web server's document root to the `html/` directory and make sure `moodledata/` resides outside of the web root. Start your server and navigate to the appropriate URL to see the app running.

## Environment Variables

Create a `.env` file at the root of the project using the `.env.example` template. Typical variables might include:

```
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=acemyx_db
DB_USERNAME=your_db_username
DB_PASSWORD=your_db_password
APP_ENV=local
APP_DEBUG=true
```

Adjust these values to match your local environment or production settings.

## Contributing

For experiments or new features, create a separate branch off of `main` so that `main` remains stable:

```bash
git checkout -b feature/my-feature
```

When your changes are ready, push the branch to GitHub and open a pull request. Include a clear description of what your changes do.

## License

This project is proprietary and not intended for public distribution.
