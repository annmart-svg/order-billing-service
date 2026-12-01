# Release Notes — v1.1.0

## Added
- Додано спеціальну базову ставку доставки `80.0` для міста Київ (`Kyiv`).
- Додано явний параметр ставки податку `taxRate` (зі значенням за замовчуванням `0.20`).

## Changed
- Збільшено коефіцієнт вартості доставки за вагу з `12.0` до `15.0` за кілограм.
- Виконано перехід від високої зв'язності (Common, Stamp, Control Coupling) до Data Coupling.

## Breaking Changes
- Змінено сигнатури функцій: `calculateDeliveryCost(city, weightKg)` приймає примітиви замість `customerProfile`.
- Видалено глобальну змінну `GLOBAL_TAX_RATE` та прапорець `modeFlag`.
- Функцію `processInvoice` розділено на `processStandardInvoice` та `processTaxExemptInvoice`.
