# Start in Krypto CRM Backend

This Django REST Framework backend provides the API for the Start in Krypto CRM and customer course portal. It handles customer profiles and applications, course content and lesson progress, PayPal checkout, and PDF invoicing.

## Local development

Use Python 3.13 and install the native libraries required by WeasyPrint 67, including Pango. Follow the [WeasyPrint installation guide](https://doc.courtbouillon.org/weasyprint/v67.0/first_steps.html#installation) for your operating system.

From the repository root, create a virtual environment and install the pinned Python dependencies.

**Windows (PowerShell)**

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS and Linux**

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Create a `.env` file next to `manage.py` with these settings. The example values let Django start locally. Replace the relevant placeholders to use Google sign-in, email delivery, or PayPal checkout.

```dotenv
DJANGO_SECRET_KEY=local-development-only-change-me
GOOGLE_CLIENT_ID=placeholder
GOOGLE_CLIENT_SECRET=placeholder
EMAIL=developer@example.com
START_IN_KRYPTO=placeholder
MAIN_API=http://127.0.0.1:4200/
PAYPAL_CLIENT_ID=placeholder
PAYPAL_SECRET=placeholder
PAYPAL_BASE_URL=https://api-m.sandbox.paypal.com
```

`EMAIL` and `START_IN_KRYPTO` are the Gmail SMTP username and password. `MAIN_API` is the frontend base URL used in verification emails and needs a trailing slash. The `.env` file is ignored by Git.

Use PayPal sandbox credentials with the sandbox base URL shown above. See the [PayPal REST API setup guide](https://developer.paypal.com/api/rest/).

Run the migrations and start Django. On Windows, use `.\.venv\Scripts\python.exe` in place of `python` in the following commands.

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Migrations create the local SQLite database. `createsuperuser` is optional and gives you access to the [Django admin](http://127.0.0.1:8000/admin/). The API routes are mounted under `/api/`.

## API routes

| Area | Example routes |
| --- | --- |
| Accounts | `/api/token/`, `/api/token/refresh/`, `/api/me/`, `/api/auth/google/` |
| CRM | `/api/company/`, `/api/customers/`, `/api/apply/`, `/api/dashboard/` |
| Customer portal | `/api/profile-customer/`, `/api/my-invoices/`, `/api/my-purchases/` |
| Courses | `/api/courses/`, `/api/lessons/`, `/api/lesson-progress/`, `/api/discount-codes/` |
| Invoicing | `/api/invoices/`, `/api/invoice-services/`, `/api/service-catalog/` |
| Checkout | `/api/paypal/create-order/`, `/api/paypal/capture-order/` |

For email and password login, `POST /api/token/` with `email` and `password`. The response sets `access_token` and `refresh_token` as HTTP-only cookies with the `Secure` and `SameSite=Lax` attributes. Browser clients on a separate allowed origin need to include credentials in their requests.

## Project layout

| Path | Responsibility |
| --- | --- |
| `crm_core/` | Django settings and URL routing |
| `auth_app/`, `customer_app/`, `company_app/`, `apply_app/` | Accounts, customer profiles, company details, and applications |
| `course_app/`, `purchase_app/`, `paypal_app/` | Course content, progress, purchases, and payment processing |
| `invoice_app/`, `dashboard_app/` | Invoicing and the CRM dashboard |
| `static/templates/` | Email and invoice templates |

## Verification

```bash
python manage.py check
python manage.py test
```
