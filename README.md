# DairyNexus — Multi-Tenant Dairy Management SaaS

DairyNexus (repository: `milk_management_system`) is an actively developed Django-based SaaS foundation for dairy businesses. It is designed around tenant organisations, branches, staff, farmers, customers, milk collections, quality-based pricing, payments, inventory, and platform administration.

> **Project status:** Active development foundation. This repository is not presented as a production-ready commercial release. Review the current limitations and branch status before using it with operational data.

## Overview

DairyNexus aims to help dairy operators manage day-to-day operations in one application:

- Manage dairy organisations, branches, roles, and staff assignments.
- Maintain farmer and customer records with linked portal accounts.
- Record milk collections and apply effective-dated SNF/FAT/Lactose pricing.
- Track payment and expense workflows.
- Manage inventory, suppliers, and stock movements.
- Provide tenant-level dashboards and a platform-owner overview.
- Keep an audit trail for important business operations.

## Implemented foundation

The current project documentation describes:

- Django 5.2-compatible project and custom UUID user model.
- Username/email authentication, sessions, password reset/change, and login throttling.
- Tenant organisations, branch memberships, roles, and explicit branch assignments.
- Customer and Farmer domain models with account linking and portal experiences.
- Effective-dated quality pricing and server-side Decimal calculations.
- Collection submission and approval workflow.
- Pending/completed payment workflow with transactional verification.
- Inventory items, suppliers, and stock movement workflow.
- Pending/approved expense recording.
- Subscription models and a superuser platform overview.
- Audit events, demo seeding, responsive templates, and security/operations documentation.

Features can evolve between branches. Check the target branch and tests before relying on any particular capability.

## Technology

- Python 3.12+
- Django 5.2
- PostgreSQL for production configuration; SQLite for local development
- Django ORM and Django templates
- WhiteNoise and Gunicorn
- Redis for production caching configuration

## Local development (Windows PowerShell)

1. Clone the repository and enter the directory:

   ```powershell
   git clone https://github.com/Mohankewat108/milk_management_system.git
   cd milk_management_system
   ```

2. Create and activate a virtual environment:

   ```powershell
   py -3.12 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   pip install -r requirements/development.txt
   ```

3. Create your local environment file:

   ```powershell
   Copy-Item .env.example .env
   ```

   Set a unique local `DJANGO_SECRET_KEY` and required environment variables in `.env`. Never commit real secrets.

4. Generate/review migrations and initialise the database:

   ```powershell
   python manage.py makemigrations accounts core organizations parties pricing collections finance inventory audit platform_admin
   python manage.py migrate
   python manage.py check
   python manage.py createsuperuser
   ```

   Review and commit migration files before any production deployment.

5. Optionally seed fictional development data and start Django:

   ```powershell
   python manage.py seed_demo_data
   python manage.py runserver
   ```

   Open http://127.0.0.1:8000/.

## Demo data

Set `DJANGO_DEMO_PASSWORD` before seeding. The demo command creates fictional identities for local testing. Do not use demo accounts or demo credentials in production.

To clear only organisations explicitly marked as demo and their dependent business records:

```powershell
python manage.py seed_demo_data --clear
```

Read the command implementation and take a database backup before running destructive commands in any environment.

## Main routes

| Route | Purpose |
|---|---|
| `/` | Public landing page |
| `/accounts/register/` | Registration |
| `/accounts/login/` | Login |
| `/business/register/` | Dairy workspace onboarding |
| `/business/<slug>/` | Business dashboard |
| `/business/<slug>/collections/` | Milk collection list |
| `/business/<slug>/pricing/` | Pricing configuration |
| `/business/<slug>/payments/` | Payments |
| `/portal/` | Customer portal |
| `/farmer/` | Farmer self-service portal |
| `/platform/` | Platform-owner control centre |
| `/healthz/` | Health check |

Confirm actual URL configuration on the branch you run.

## Tests and checks

Run the project's automated checks in the configured environment:

```powershell
python manage.py check
python manage.py test
pytest
```

For migration validation:

```powershell
python manage.py makemigrations --check --dry-run
```

Review the GitHub Actions tab for the latest workflow results.

## Security notes

- Keep `.env`, secret keys, SMTP passwords, and production credentials out of Git.
- Use unique secrets and a transactional email provider for deployed environments.
- Use fictional demo data for local development only.
- Review tenant, branch, and role permissions before handling real dairy data.
- Do not treat local Docker Compose configuration as a production deployment procedure.

## Current limitations and release readiness

The project documentation identifies work still outstanding, including advanced supplier purchasing/payables, double-entry accounting, invoice/statement generation, subscription charging and plan-limit enforcement, notification delivery, exports, richer reporting, background jobs, MFA, email verification, production SMTP setup, invitation resend/revoke UI, database-level row-level security, and reviewed/committed migrations.

Legacy PHP data migration is not verified: the README notes that the referenced SQL dump is absent and that a current MySQL export/schema is needed before planning a cutover.

See the repository's `docs/` directory for architecture, security, operations, and legacy-audit details. Do not assume a feature branch is merged into `main`; inspect branches and pull requests.

## Contribution workflow

1. Create a focused feature branch.
2. Keep changes scoped to one concern.
3. Add or update tests.
4. Run Django checks and tests locally.
5. Document configuration changes and migrations.
6. Open a pull request with a clear summary and verification notes.

## License

No license is asserted by this README. Check the repository's license file and original PHP project licensing before reuse or redistribution.
