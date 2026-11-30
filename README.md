# testRigor: Smoke Tests for E-commerce

Automated Smoke Test Suite for an E-commerce web application built with **testRigor AI** and integrated into **GitHub Actions** CI/CD pipeline.

## 📎 Project Links
- **Public Test Suite & Live Reports:** [Open testRigor Suite](https://app.testrigor.com/public/5uhyNM7PyAe5odCy5)
- **CI/CD Workflow:** [GitHub Actions](../../actions)

## 🍁 Smoke Test Suite

The suite covers core user flows prioritized by business impact and security:

| # | Priority | Test Case Name | Coverage Area |
|---|---|---|---|
| 1 | **Critical** | `Place Order with New User Account` | **Full E2E Flow:** Registration, Cart, Payment Confirmation & Account Deletion |
| 2 | **Critical** | `Search Product` | Product Search & Filtering |
| 3 | **Critical** | `Add Products to Cart` | Catalog & Shopping Cart Addition |
| 4 | **High** | `Remove Product from Cart` | Shopping Cart Management |
| 5 | **High** | `Negative: Login with Invalid Credentials` | Authentication & Security Validation |

## 🔐 CI/CD Integration (GitHub Actions)

Tests are triggered automatically via the **testRigor REST API** on every push to the `main` branch or manually via `workflow_dispatch`.

- **Workflow file:** `.github/workflows/action.yaml`
- **Security:** Sensitive credentials (`API_KEY` and `APP` Suite ID) are stored securely in **GitHub Repository Secrets**.
