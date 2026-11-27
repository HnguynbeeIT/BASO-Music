# BASO-Music

Web application for music streaming and management built with PHP / Laravel.

## Installation Guide

### Navigate to XAMPP `htdocs`

**On Windows:**
```bash
cd C:\xampp\htdocs
```

**On macOS:**
```bash
cd /Applications/XAMPP/htdocs
```

### Clone the Project

```bash
git clone https://github.com/HnguynbeeIT/BASO-Music.git
```

### Install Dependencies

```bash
cd BASO-Music
composer install
```

### Create `.env` File from `.env.example`

```bash
cp .env.example .env
```

### Set Up Database and Run Migrations

**Run migrations:**
```bash
php artisan migrate
```

**Seed sample data into the database:**
```bash
php artisan db:seed
```

**Drop and re-run migrations with seeding:**
```bash
php artisan migrate:fresh --seed
```

### Run the Project

```bash
php -S localhost:8000 -t public
```

---

## Ownership, Maintenance & Copyright

- **Owned & Operated by:** **Công ty HNT (HNT)**
- **Author & Maintainer:** **[HnguynbeeIT](https://github.com/HnguynbeeIT)**

© 2026 **Công ty HNT (HNT)**. All ownership, operational, and copyright rights for this repository are held by **Công ty HNT (HNT)**, authored and maintained by **HnguynbeeIT**.
