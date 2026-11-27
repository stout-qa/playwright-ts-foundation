# playwright-ts-foundation

Базовий каркас проєкту для автоматизованого тестування (UI та API) на **Playwright** та **TypeScript**.

## Структура проєкту

- `.github/workflows/playwright.yml` — CI-пайплайн GitHub Actions
- `src/pages/` — Page Object класи
- `src/fixtures/` — кастомні фікстури (`test.extend`)
- `src/utils/` — хелпери та генератори даних
- `tests/ui/` — UI-сценарії
- `tests/api/` — API-тести (`APIRequestContext`)
- `playwright.config.ts` — конфігурація Playwright
- `tsconfig.json` — налаштування суворого TypeScript

## Команди запуску

```bash
# Встановлення залежностей
npm ci

# Встановлення браузерів Playwright
npx playwright install --with-deps

# Запуск тестів
npx playwright test

# Перегляд HTML-звіту
npx playwright show-report
```
