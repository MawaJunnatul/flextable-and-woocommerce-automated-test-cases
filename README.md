# WPPool Automation Suite

This repository contains **Playwright** automation tests for the **FlexTable** WordPress plugin and a **WooCommerce** store implementation. Ideally suited for validating plugin functionality and e-commerce flows in a block-based WooCommerce environment.

## 🚀 Features

- **FlexTable Tests**: Automates creating TABLES from Google Sheets, verifying creation, editing, deleting, and frontend rendering.
- **WooCommerce Tests**: Covers end-to-end guest checkout, verifying Block-based cart/checkout flows, account creation, and user order history.
- **CI/CD Integrated**: Fully configured **GitHub Actions** workflow to run tests automatically on push.

## 🛠️ Prerequisites

- **Node.js**: v14 or higher (LTS recommended).
- **npm**: Comes with Node.js.

## 📦 Setup

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd wppool
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Install Playwright Browsers:**
   ```bash
   npx playwright install --with-deps
   ```

4. **Configure Environment:**
   - Copy `.env.example` to `.env`:
     ```bash
     cp .env.example .env
     ```
   - Edit `.env` and fill in your details:
     ```ini
     WP_BASE_URL=http://your-site.local
     WP_USERNAME=admin
     WP_PASSWORD=your_password
     GOOGLE_SHEET_URL=https://docs.google.com/spreadsheets/d/your-sheet-id...
     CUSTOMER_PASSWORD=TestPassword123!
     ```

## 🏃‍♂️ Running Tests

We have configured convenient NPM scripts for you:

| Command | Description |
| :--- | :--- |
| `npm run test:flextable` | Run only **FlexTable** tests. |
| `npm run test:woo` | Run only **WooCommerce** tests. |
| `npm test` | Run **ALL** tests. |
| `npm run report` | Open the HTML test report. |

## 🤖 CI/CD (GitHub Actions)

The project includes volume-ready automation via GitHub Actions.

### 1. Triggering Tests
- **Automatic**: Tests run on every `push` or `pull_request` to `main`/`master`.
- **Manual**: Go to **Actions** -> **Playwright Tests** -> **Run workflow**.

### 2. Required Secrets
For tests to pass in the cloud, you **MUST** configure these **Repository Secrets** in GitHub (*Settings -> Secrets and variables -> Actions*):

- `WP_BASE_URL`
- `WP_USERNAME`
- `WP_PASSWORD`
- `GOOGLE_SHEET_URL`
- `CUSTOMER_PASSWORD` (Optional, defaults to 'TestPassword123!')

### 3. Viewing Reports
After a workflow run completes:
1. Go to the run summary page.
2. Scroll down to **Artifacts**.
3. Download `playwright-report` to view the full HTML results properly.

## 📂 Project Structure

- `tests/`: Contains all test files (`flextable.spec.ts`, `woocommerce.spec.ts`).
- `.github/workflows/`: CI/CD configuration files.
- `playwright.config.ts`: Main Playwright configuration.
- `.env`: Local environment variables (git-ignored).
