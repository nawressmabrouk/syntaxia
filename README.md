# Syntaxia Formation

Syntaxia Formation is a training management application built with Symfony 7.4 and Doctrine ORM. It allows visitors to browse available courses, participants to create accounts and view their enrollments, and administrators to manage courses and participants.

## Features

- Browse the home page and the available training catalog
- Search formations and participants by name
- Register participants and authenticate with email and password
- View the formations assigned to the logged-in participant
- Create, edit, and delete formations
- List, edit, search, and delete participants
- Restrict administration routes to users with the `ROLE_ADMIN` role
- Responsive Symfony/Twig interface

## Tech Stack

- PHP 8.2 or newer
- Symfony 7.4
- Doctrine ORM 3
- Twig
- MySQL 8 or MariaDB
- Composer

## Project Structure

```text
config/       Symfony configuration and security rules
migrations/   Doctrine database migrations
public/       Web entry point and public assets
src/
  Controller/ HTTP controllers
  Entity/     Doctrine entities
  Form/       Symfony form types
  Repository/ Custom database queries
templates/    Twig templates
```

## Prerequisites

- PHP 8.2+
- Composer
- MySQL 8 or MariaDB
- Apache or PHP's built-in web server
- A browser

For a local XAMPP installation, ensure the PHP and MySQL executables are available and start Apache and MySQL from the XAMPP control panel.

## Installation on Windows

1. Clone the project:

```powershell
git clone https://github.com/nawressmabrouk/formation.git
cd formation
```

2. Install the PHP dependencies:

```powershell
composer install
```

3. Create a local environment file:

```powershell
Copy-Item .env .env.local
```

4. Update `.env.local` with a local application secret and database credentials:

```dotenv
APP_SECRET=replace-with-a-random-secret
DATABASE_URL="mysql://root:@127.0.0.1:3306/db_formation?serverVersion=8.0&charset=utf8mb4"
```

5. Create the database and generate the schema from the Doctrine entities:

```powershell
php bin/console doctrine:database:create
php bin/console doctrine:schema:create
php bin/console cache:clear
```

If the database already exists, omit `doctrine:database:create`.

6. Start the development server:

```powershell
php -S 127.0.0.1:8000 -t public
```

Open <http://127.0.0.1:8000> in your browser.

## Using Symfony CLI

If Symfony CLI is installed, the project can instead be started with:

```powershell
symfony server:start
```

## Routes

| Route | Purpose |
| --- | --- |
| `/` | Home page |
| `/listFormations` | Formation catalog and search |
| `/createParticipant` | Participant registration |
| `/login` | Participant login |
| `/mes-formations` | Logged-in participant's formation |
| `/admin/listParticipant` | Participant administration |
| `/admin/createFormation` | Formation administration |

Routes under `/admin` require `ROLE_ADMIN`.

## Database Entities

- **Formation**: title, price, duration, start date, image, and related participants
- **Participant**: name, email, subscription status, job title, telephone, formation, password, and roles

## Useful Commands

```powershell
php bin/console about
php bin/console doctrine:mapping:info
php bin/console doctrine:schema:validate
php bin/console cache:clear
php bin/console debug:router
```

## License

No license has been declared for this project. See the repository owner if you plan to reuse or distribute the code.
