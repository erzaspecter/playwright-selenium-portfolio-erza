# 🧪 QA Automation Portfolio – Erza

![Playwright](https://img.shields.io/badge/Playwright-45ba4b?style=for-the-badge&logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-17202C?style=for-the-badge&logo=cypress&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

> Kumpulan project automation QA: UI testing, API testing, performance testing, dan CI/CD, menggunakan Playwright, Selenium, Cypress, Karate, REST Assured, dan k6.

---

## 📚 Daftar Project

| # | Project | Jenis Test | Tools / Stack |
|---|---|---|---|
| 01 | [saucelabs-playwright](projects/01-saucelabs-playwright) | UI E2E: login, cart, checkout, data-driven, load | Playwright, JavaScript, POM, Cucumber (BDD) |
| 02 | [api-playwright](projects/02-api-playwright) | API: CRUD user & posts, validasi schema | Playwright API, JavaScript |
| 03 | [selenium-java](projects/03-selenium-java) | UI | Selenium, Java, TestNG, Maven |
| 04 | [selenium-java-service-portal](projects/04-selenium-java-service-portal) | UI | Selenium, Java, TestNG, Maven |
| 05 | [selenium-java-energy](projects/05-selenium-java-energy) | UI | Selenium, Java, TestNG, Maven |
| 06 | [api-rest-assured](projects/06-api-rest-assured) | API | REST Assured, Java |
| 07 | [travel-booking-playwright](projects/07-travel-booking-playwright) | UI | Playwright, JavaScript, Cucumber (BDD) |
| 08 | [cypress-ui-automation](projects/08-cypress-ui-automation) | UI | Cypress, JavaScript |
| 09 | [karate-api-testing](projects/09-karate-api-testing) | API | Karate, Java, Maven |
| 10 | [k6](projects/10-k6) | Performance / load | k6, JavaScript |
| 11 | [selenium-java-orangehrm](projects/11-selenium-java-orangehrm) | UI + Allure report | Selenium, Java, Maven, Allure |
| 12 | [orangehrm-playwright](projects/12-orangehrm-playwright) | UI: login, modul PIM | Playwright, TypeScript, GitHub Actions |
| 13 | [subscription-store-playwright](projects/13-subscription-store-playwright) | UI | Playwright, JavaScript, Cucumber (BDD) |
| 14 | [fullstack-webapp-ci-cd](projects/14-fullstack-webapp-ci-cd) | UI E2E pada web app fullstack | Playwright, GitHub Actions CI |

---

## 📁 Struktur Repo

```
├── projects/                   # Semua project test (01–14)
│   ├── 01-saucelabs-playwright/
│   ├── ...
│   └── 14-fullstack-webapp-ci-cd/
├── .github/workflows/          # CI/CD (GitHub Actions)
└── allure-results/             # Output Allure (contoh)
```

---

## ⚙️ Cara Menjalankan

Setiap project berdiri sendiri. Masuk ke folder project, lalu ikuti README di dalamnya.

**Playwright (contoh):**

```bash
cd projects/01-saucelabs-playwright
npm install
npx playwright install
npx playwright test
```

**Selenium Java (contoh):**

```bash
cd projects/03-selenium-java
mvn clean test
```

**k6 (contoh):**

```bash
cd projects/10-k6
k6 run scripts/smoke-test.js
```

---

## 🔄 CI/CD

Saat ini pipeline GitHub Actions (`.github/workflows/playwright.yml`) berjalan untuk **project 14** saat ada push atau pull request ke `main` yang menyentuh folder project tersebut. Pipeline meliputi:

1. Install dependencies dan build frontend
2. Jalankan frontend dan tunggu server siap
3. Jalankan Playwright test (Chromium)

---

## 📬 Kontak

**Erza** – QA Automation Engineer
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/erzaspecter)
