# CMS - Complaint Management System: Laravel on CentOS Stream 10

## Overview
End-to-end deployment of a role-based Laravel 11 web application for managing customer complaints across geographic zones. Migrated from a Windows 11 XAMPP dev environment to a hardened CentOS Stream 10 production server.

## Architecture
`Client Browser` -> `Apache httpd` -> `Laravel 11` -> `MariaDB 10.11`  
Frontend: `Vite + TailwindCSS` | Auth: `Custom Guards` | Queue: `Database Driver`

## Key Deployment Steps

### 1. LAMP Stack & Dependencies
- Installed Apache, PHP 8.2 from Remi repo, and MariaDB 10.11
- Installed Composer and Node.js 20 for build pipeline
- Configured `firewalld` to allow port 8000/443

### 2. Application Build
- Extracted source code to `/var/www/html/complaint-app`
- Ran `composer install --optimize-autoloader --no-dev`
- Built frontend assets with `npm run build`
- Configured `.env` for production and cleared config cache

### 3. Security Hardening
- **Critical Fix**: Patched `SecureHeaders` middleware to respect `SESSION_SECURE_COOKIE` config instead of hardcoding `true`
- Applied correct SELinux contexts to `storage/` and `bootstrap/cache/`
- Set strict file permissions: `775` for storage, `644` for files
- Disabled drive/clipboard redirection in session config

### 4. Database
- Imported schema: `complaint_management.sql`
- Configured MariaDB to use `mysql_native_password` for TCP connections
- Created dedicated DB user for production

## Known Issues Resolved
1.  **Secure Cookies over HTTP**: Middleware was forcing `Secure=true` breaking logins. Fixed to use config value.
2.  **CRLF in .env**: Windows line endings broke Laravel config parsing. Stripped with `sed`.
3.  **MariaDB Auth**: Root defaulted to `unix_socket`. Switched to password auth for Laravel TCP connection.

## Technologies Used
`Laravel 11`, `PHP 8.2`, `MariaDB`, `Apache httpd`, `CentOS Stream 10`, `Vite`, `TailwindCSS`, `Composer`, `SELinux`, `systemd`

## Outcome
Delivered a stable, production-ready CMS with dual authentication for Admin and Portal users. Application is now deployable to cPanel/JazzCloud with documented deployment guide.