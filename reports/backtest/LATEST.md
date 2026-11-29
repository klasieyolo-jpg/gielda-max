# Backtest (2y, dane dzienne) — start 300 zł

Okres: 2025-01-30 → 2026-11-27 · kurs USD/PLN użyty do przeliczeń: 4.0791

| Strategia | Koniec | Wynik | CAGR | Max spadek | Sharpe | Sortino | Transakcje | Trafność | Profit factor | Oczekiwana/transakcję | 1. połowa / 2. połowa | Monte Carlo: ryzyko bankructwa / mediana |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| A — V6 spółki momentum 60d, top2, 2x (zwycięzca reguły, zamrożony) | 64 zł | -79% | -57% | -84% | -0.42 | -0.51 | 64 | 36% | 0.60 | -3.41 zł | -64% / -40% | 80% / -91% |
| B — V4 lewarowane ETF + filtr rynku, 2x (sterowany przez AI) | 2297 zł | +666% | +205% | -80% | 1.55 | 1.65 | 22 | 59% | 1.30 | +101.60 zł | +526% / +22% | 2% / +617% |
| C — C1 odwrotne ETF na spadki (QQQ pod średnią 200d), 1x (zwycięzca rundy 2, zamrożony) | 149 zł | -50% | -32% | -52% | -0.76 | -0.21 | 5 | 0% | 0.00 | -29.63 zł | +0% / -50% | 0% / -50% |
| D — Agent AI (Gemini) — sam wybiera, kupuje i sprzedaje, dźwignia do 3x | 300 zł | +0% | +0% | 0% | 0.00 | 0.00 | 0 | 0% | ∞ | +0.00 zł | +0% / +0% | za mało transakcji |
| E — Agent AI x2: 3.5-flash proponuje, flash-lite recenzuje, dźwignia do 3x | 300 zł | +0% | +0% | 0% | 0.00 | 0.00 | 0 | 0% | ∞ | +0.00 zł | +0% / +0% | za mało transakcji |
| Benchmark: kup i trzymaj QQQ | 375 zł | +25% | +13% | -23% | 0.64 | 0.86 | 0 | 0% | ∞ | +0.00 zł | +19% / +5% | za mało transakcji |

## Jak to czytać (uczciwie)
- To **wynik hipotetyczny** na danych historycznych, nie osiągnięty zysk.
- **Survivorship bias:** lista spółek wybrana dziś (wiemy, które były gorące) — to zawyża wynik.
- Wejście po cenie zamknięcia, stopy na open/low dnia; koszty = założenia z configu.
- 'Ryzyko bankructwa' = odsetek losowych przetasowań transakcji kończących się spadkiem poniżej progu.
- Strategia jest wiarygodniejsza, jeśli zarabia w **obu** połowach okresu, a nie tylko w jednej.
