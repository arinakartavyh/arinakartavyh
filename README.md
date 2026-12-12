# Арина Картавых

**Machine Learning · Data Science** | НИУ ВШЭ, Санкт-Петербург

Бакалавриат «Управление бизнесом» (2 курс, выпуск 2029), майнор «Нейросетевые технологии». Соединяю машинное обучение и бизнес-контекст: формулирую задачу через метрику, важную продукту, строю валидацию без утечек и довожу результат до решения, понятного заказчику.

## Проекты

| Проект | Задача | Результат | Стек |
|---|---|---|---|
| [UK Gender Pay Gap](https://github.com/arinakartavyh/uk-gender-pay-gap-ml) | Регрессия гендерного разрыва в оплате по отчётам британских работодателей | Ансамбль PyTorch MLP + CatBoost: MAE 5.39 ± 0.12 п.п. против 10.94 у baseline (−51%), R² 0.637 на 10 групповых разбиениях; лучше MLP-бейзлайна во всех 10 | PyTorch, CatBoost, scikit-learn, pandas |
| [X5 Uplift Targeting](https://github.com/arinakartavyh/x5-uplift-targeting) | Uplift-моделирование: кому отправлять SMS, чтобы максимизировать прибыль | S-learner на отложенной выборке: uplift 12.7 п.п. в топ-10% против 3.3 п.п. в среднем; рассылка топ-40% даёт 1.16 млн ₽ на 1 млн клиентов против 0.55 млн ₽ при рассылке всем | LightGBM, scikit-uplift, pandas |
| [Marketplace Review Insights](https://github.com/arinakartavyh/marketplace-review-insights) | Классификация аспектов жалоб в отзывах, дообучение rubert-tiny2 | rubert-tiny2: macro-F1 0.636 ± 0.019 против 0.565 у словарного baseline (5 фолдов); структура жалоб по 48 тыс. негативных отзывов | PyTorch, Transformers, scikit-learn |
| [Fresh Demand Forecasting](https://github.com/arinakartavyh/fresh-demand-forecasting) | Прогноз спроса на скоропортящиеся товары с учётом дефицита, оптимальный заказ (newsvendor) | WAPE 29.9% против 32.5% у лучшего baseline на 50 тыс. рядов; восстановление спроса снижает смещение с −38% до −1%; квантильный заказ снижает потери при всех трёх маржах | LightGBM, pandas, NumPy |

## Достижения

- **CUP Russia 2026**: полуфинал (20 команд из 5 000+ участников), приз симпатий жюри; тимлид команды из 6 человек и аналитик
- **CUP Moscow 2026**: High Quality Award (топ-15% решений)
- **Кейс-чемпионаты Альфа-Банка, «Алабуги», Kept** (2025/26): тимлид, 4 чемпионата постоянным составом, топ-10 в 3 из 4
- **Кейс-чемпионат Setl Group**: 2 место из 36 команд

## Навыки

- **ML / DL:** scikit-learn, PyTorch, CatBoost; линейные модели, градиентный бустинг, MLP, CNN, трансформеры; кросс-валидация, бутстреп, анализ ошибок
- **Данные:** Python (pandas, NumPy), SQL, Excel и Google Sheets (сводные таблицы, дашборды), matplotlib, seaborn
- **Инструменты:** Git, pytest, Jupyter, PyCharm, Figma
- **Языки:** русский (родной), английский (C1), французский и испанский (базовый)

## Контакты

[arinakartavyh@gmail.com](mailto:arinakartavyh@gmail.com) · [Telegram](https://t.me/arinakartavykh)
