# Kifa’a — AI-Powered Career Digital Twin Platform

## Overview

Kifa’a is an AI-powered career development platform designed to bridge the gap between individuals' existing skills and evolving job market requirements through Digital Twin technology.

The platform analyzes CVs, extracts professional skills, identifies skill gaps, recommends personalized learning opportunities, and tracks career readiness through an interactive dashboard.

Developed as a Computer Science graduation project at **Umm Al-Qura University, 2026**.

## Key Features

- User authentication and account management.
- AI-powered CV analysis.
- PDF and DOCX CV file support.
- Automated job title and skill extraction.
- AI-based job market skill generation.
- Automated weekly job market skills synchronization.
- Detection of newly in-demand skills.
- Personalized skill gap analysis.
- Digital Twin career readiness score.
- Interactive dashboard with skill statistics and charts.
- Personalized course recommendations for missing skills.
- Skill impact simulation.
- Course completion tracking.
- Career profile management and editing.
- CV re-analysis.
- Light and dark appearance modes.

## Technologies Used

| Category | Technologies |
|---|---|
| Backend | Laravel, PHP |
| Frontend | Blade, Livewire, Volt, Flux UI |
| Styling | Tailwind CSS |
| Database | MySQL |
| Build Tools | Vite, npm |
| Programming Languages | PHP, JavaScript |
| Artificial Intelligence | OpenAI API |
| Version Control | Git, GitHub |

## System Architecture

Kifa’a follows Laravel's Model-View-Controller (MVC) architecture with a dedicated service layer for business logic and AI integration.

- **Controllers:** Handle application requests and user interactions.
- **Models:** Manage database entities and relationships.
- **Services:** Handle business logic, AI-powered CV analysis, market skill generation, and course recommendations.
- **Commands:** Manage scheduled job market synchronization.
- **Views:** Provide interactive user interfaces.
- **Database:** Stores user profiles, skills, career interests, and learning progress.

## Requirements

Before running the project, make sure the following tools are installed:

- PHP 8.2 or higher, subject to Composer dependency requirements.
- Composer.
- Node.js.
- npm.
- MySQL.
- Git.
- Valid OpenAI API credentials for AI-powered features.

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/leno-7/kifaa.git
cd kifaa
```

Alternatively, download the repository as a ZIP file, extract it, and open the project folder in your terminal.

### 2. Install PHP Dependencies

```bash
composer install
```

### 3. Install Frontend Dependencies

```bash
npm install
```

### 4. Create the Environment File

For macOS or Linux:

```bash
cp .env.example .env
```

For Windows:

```bash
copy .env.example .env
```

### 5. Generate the Application Key

```bash
php artisan key:generate
```

### 6. Configure the Database

Create a MySQL database:

```sql
CREATE DATABASE Kifaa;
```

Open the `.env` file and configure the database settings:

```env
APP_NAME=Kifaa

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=Kifaa
DB_USERNAME=root
DB_PASSWORD=
```

Update the database username, password, and port according to your local MySQL configuration.

### 7. Configure OpenAI API

Kifa’a integrates OpenAI to support:

- AI-powered CV analysis.
- Job title and skill extraction.
- Job market skill generation.
- Weekly job market skills synchronization.
- Personalized course recommendations.

Add the following configuration to your `.env` file:

```env
OPENAI_CV_KEY=your_openai_key_here
OPENAI_MARKET_KEY=your_openai_key_here
OPENAI_JOB_MARKET_KEY=your_openai_key_here
OPENAI_COURSE_RECOMMENDATION_KEY=your_openai_key_here

OPENAI_MODEL=gpt-4.1-mini
OPENAI_URL=https://api.openai.com/v1/responses
```

These environment variables correspond to the OpenAI configuration defined in `config/services.php`.

Valid OpenAI API credentials are required for AI-powered features.

**Security Note:** Never expose real API keys in GitHub repositories, public ZIP files, documentation, or source code.

### 8. Run Database Migrations

```bash
php artisan migrate
```

If database seeders are required:

```bash
php artisan migrate --seed
```

### 9. Create the Storage Link

```bash
php artisan storage:link
```

## Running the Application

Open two terminal windows inside the project directory.

### Terminal 1 — Frontend Development Server

```bash
npm run dev
```

Keep this terminal running.

### Terminal 2 — Laravel Application Server

```bash
php artisan serve
```

Open the application in your browser:

http://127.0.0.1:8000

## Supported CV File Formats

The platform supports the following CV file formats:

- PDF
- DOCX

## Main User Workflow

1. Register or log in to the platform.
2. Upload a CV file.
3. Review the AI-extracted job title and professional skills.
4. Confirm the career profile.
5. Access the Digital Twin dashboard.
6. Review existing skills and identified skill gaps.
7. Explore personalized course recommendations.
8. Simulate the impact of acquiring missing skills.
9. Track course completion and career readiness.
10. Update the career profile manually when needed.
11. Re-analyze the CV to reflect new skills and experience.
12. Receive newly in-demand skill updates through weekly job market synchronization.

## Digital Twin Dashboard

The Digital Twin dashboard provides an interactive representation of the user's current career readiness.

It includes:

- Career readiness score.
- Existing professional skills.
- Missing job market skills.
- Skill statistics and visual charts.
- Personalized learning recommendations.
- Skill impact simulation.
- Learning progress tracking.
- Newly in-demand skills.

The dashboard helps users understand their current professional profile and identify opportunities for career development.

## Weekly Job Market Skills Synchronization

Kifa’a includes an automated weekly synchronization feature designed to monitor evolving job market requirements.

The system analyzes the user's selected career interest, identifies newly in-demand skills, and compares them with the user's existing skills and previously identified skill gaps.

If a newly identified skill is missing from the user's profile, it is added to the missing skills list and displayed with a **Newly in Demand** badge.

### Manual Synchronization

Run the following command to trigger job market synchronization manually:

```bash
php artisan skills:sync-job-market
```

### Scheduled Synchronization

The synchronization command is scheduled in `routes/console.php`:

```php
Schedule::command('skills:sync-job-market')
    ->weeklyOn(1, '09:00');
```

The command is scheduled to run every Monday at 9:00 AM according to the application's configured timezone.

To run the Laravel scheduler locally:

```bash
php artisan schedule:work
```

The Laravel scheduler must be active for automatic synchronization to execute.

## Course Recommendations

The platform provides personalized course recommendations based on the user's identified skill gaps.

This feature helps users discover relevant learning opportunities and develop skills aligned with their career interests.

Users can track course completion and update their career readiness as they acquire new skills.

## Skill Impact Simulation

The skill impact simulation feature allows users to explore how acquiring missing skills could improve their Digital Twin career readiness score.

This supports informed learning decisions and helps users prioritize their professional development.

## Project Structure

```text
app/
    Http/Controllers/
    Models/
    Services/
    Console/Commands/

config/
    services.php

resources/
    views/
    css/
    js/

routes/
    web.php
    console.php

database/
    migrations/

public/
    images/
```

## Production Build

To compile frontend assets for production:

```bash
npm run build
```

## Useful Commands

| Command | Description |
|---|---|
| `composer install` | Install PHP dependencies |
| `npm install` | Install frontend dependencies |
| `php artisan key:generate` | Generate the application key |
| `php artisan migrate` | Run database migrations |
| `php artisan migrate --seed` | Run migrations and seed the database |
| `php artisan serve` | Start the Laravel development server |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build production frontend assets |
| `php artisan storage:link` | Create the storage link |
| `php artisan optimize:clear` | Clear Laravel caches |
| `php artisan skills:sync-job-market` | Run job market skills synchronization |
| `php artisan schedule:work` | Run the Laravel scheduler locally |

## Troubleshooting

### Application Key Is Missing

Run:

```bash
php artisan key:generate
```

### Database Connection Issues

Ensure that:

- MySQL is running.
- The required database has been created.
- The database credentials in `.env` are correct.
- Database migrations have been executed.

### Frontend Assets Are Not Loading

Install frontend dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

### Changes Are Not Appearing

Clear Laravel caches:

```bash
php artisan optimize:clear
```

Then refresh the browser.

### AI Features Are Not Working

Verify that the OpenAI API credentials are configured correctly in `.env`:

```env
OPENAI_CV_KEY=your_openai_key_here
OPENAI_MARKET_KEY=your_openai_key_here
OPENAI_JOB_MARKET_KEY=your_openai_key_here
OPENAI_COURSE_RECOMMENDATION_KEY=your_openai_key_here

OPENAI_MODEL=gpt-4.1-mini
OPENAI_URL=https://api.openai.com/v1/responses
```

Without valid API credentials, AI-powered features such as CV analysis, job market skill generation, weekly synchronization, and course recommendations will not function correctly.

After updating the environment configuration, clear the application cache:

```bash
php artisan optimize:clear
```

### Scheduled Tasks Are Not Running

Ensure that the Laravel scheduler is active:

```bash
php artisan schedule:work
```

### Resetting the Database

To recreate database tables:

```bash
php artisan migrate:fresh
```

To recreate database tables and run seeders:

```bash
php artisan migrate:fresh --seed
```

**Warning:** These commands delete existing database tables and their data. Use them only in development environments when a complete database reset is intended.

## Security and Configuration

The real `.env` file is excluded from the repository because it contains private configuration and sensitive credentials.

Use `.env.example` as a template for creating a local environment configuration.

The following files and directories should not be committed:

- `.env`
- `vendor/`
- `node_modules/`

Dependencies can be installed using:

```bash
composer install
npm install
```

Always keep API keys, database credentials, and personal user information secure.

## Academic Information

| Item | Details |
|---|---|
| Project Name | Kifa’a |
| University | Umm Al-Qura University |
| Department | Computer Science and Artificial Intelligence |
| Project Type | Graduation Project |
| Field | Computer Science |
| Year | 2026 |

## License

This project was developed as an academic graduation project at Umm Al-Qura University.

Refer to the repository's license file for applicable licensing terms.
