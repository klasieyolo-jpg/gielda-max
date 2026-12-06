# Backtest (2y, dane dzienne) — start 300 zł

Okres: 2025-02-05 → 2026-12-04 · kurs USD/PLN użyty do przeliczeń: 4.1039

| Strategia | Koniec | Wynik | CAGR | Max spadek | Sharpe | Sortino | Transakcje | Trafność | Profit factor | Oczekiwana/transakcję | 1. połowa / 2. połowa | Monte Carlo: ryzyko bankructwa / mediana |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| A — V6 spółki momentum 60d, top2, 2x (zwycięzca reguły, zamrożony) | 68 zł | -77% | -56% | -84% | -0.39 | -0.47 | 64 | 36% | 0.63 | -3.34 zł | -57% / -47% | 77% / -91% |
| B — V4 lewarowane ETF + filtr rynku, 2x (sterowany przez AI) | 2297 zł | +666% | +205% | -80% | 1.55 | 1.65 | 22 | 59% | 1.30 | +101.60 zł | +506% / +26% | 2% / +617% |
| C — C1 odwrotne ETF na spadki (QQQ pod średnią 200d), 1x (zwycięzca rundy 2, zamrożony) | 145 zł | -52% | -33% | -54% | -0.79 | -0.24 | 6 | 0% | 0.00 | -24.97 zł | +0% / -52% | 0% / -51% |
| D — Agent AI (Gemini) — sam wybiera, kupuje i sprzedaje, dźwignia do 3x | 300 zł | +0% | +0% | 0% | 0.00 | 0.00 | 0 | 0% | ∞ | +0.00 zł | +0% / +0% | za mało transakcji |
| E — Agent AI x2: 3.5-flash proponuje, flash-lite recenzuje, dźwignia do 3x | 300 zł | +0% | +0% | 0% | 0.00 | 0.00 | 0 | 0% | ∞ | +0.00 zł | +0% / +0% | za mało transakcji |
| Benchmark: kup i trzymaj QQQ | 374 zł | +25% | +13% | -23% | 0.63 | 0.85 | 0 | 0% | ∞ | +0.00 zł | +17% / +6% | za mało transakcji |

## Jak to czytać (uczciwie)
- To **wynik hipotetyczny** na danych historycznych, nie osiągnięty zysk.
- **Survivorship bias:** lista spółek wybrana dziś (wiemy, które były gorące) — to zawyża wynik.
- Wejście po cenie zamknięcia, stopy na open/low dnia; koszty = założenia z configu.
- 'Ryzyko bankructwa' = odsetek losowych przetasowań transakcji kończących się spadkiem poniżej progu.
- Strategia jest wiarygodniejsza, jeśli zarabia w **obu** połowach okresu, a nie tylko w jednej.
