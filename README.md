# Рецепти – Лабораториска вежба 2

Flutter апликација за прегледување рецепти со користење на [TheMealDB API](https://www.themealdb.com/api.php).

## Функционалности

| # | Екран | Endpoint | Што прави |
|---|-------|----------|-----------|
| 1 | **Категории** (почетен) | `categories.php` | Листа на картички со име, слика и краток опис на секоја категорија. Пребарување на категории (по име и опис), pull-to-refresh. |
| 2 | **Јадења по категорија** | `filter.php?c={category}` | Grid со слика и име на јадењата. Пребарување преку `search.php?s={query}` – резултатите се филтрираат само на избраната категорија (debounce 400 ms). |
| 3 | **Детален рецепт** | `lookup.php?i={id}` | Слика, име, категорија, потекло, тагови, состојки со количини, инструкции по чекори и копче за YouTube (ако постои). |
| 4 | **Рандом рецепт на денот** | `random.php` | Копче 🎲 во AppBar (на почетниот екран и на екранот со јадења). Го прикажува целиот рецепт, со копче за нов рандом рецепт. |

Сите екрани имаат индикатор за вчитување, порака за грешка со „Обиди се повторно“ и порака кога нема резултати.

## Структура на проектот

```
lib/
├── main.dart                       # MaterialApp, тема, почетен екран
├── models/
│   ├── meal_category.dart          # категорија (categories.php)
│   ├── meal_summary.dart           # скратено јадење (filter.php)
│   ├── meal.dart                   # целосен рецепт (lookup / search / random)
│   └── ingredient.dart             # состојка + количина
├── services/
│   └── meal_api_service.dart       # сите HTTP повици кон TheMealDB
├── screens/
│   ├── categories_screen.dart      # 1. листа од категории
│   ├── meals_screen.dart           # 2. grid со јадења по категорија
│   └── meal_detail_screen.dart     # 3. и 4. детален / рандом рецепт
└── widgets/
    ├── app_network_image.dart      # слика со loading/error состојба
    ├── category_card.dart          # картичка за категорија
    ├── meal_grid_tile.dart         # елемент од grid-от
    ├── ingredient_tile.dart        # ред во листата на состојки
    ├── random_meal_button.dart     # копче за рандом рецепт во AppBar
    ├── search_field.dart           # поле за пребарување
    └── status_views.dart           # ErrorView / EmptyView
```

## Стартување

Потребно: Flutter 3.22 или понов.

```bash
# 1. Генерирај ги платформските фолдери (постоечките фајлови нема да се пребришат)
flutter create --org com.example --project-name recipes_app --platforms android,ios .

# 2. Инсталирај ги пакетите
flutter pub get

# 3. Стартувај на емулатор / уред
flutter run
```

Користени пакети: [`http`](https://pub.dev/packages/http), [`url_launcher`](https://pub.dev/packages/url_launcher).

## Screenshots

| Категории | Пребарување категории | Јадења по категорија |
|:---:|:---:|:---:|
| <img src="screenshots/01_categories.png" width="230"> | <img src="screenshots/02_categories_search.png" width="230"> | <img src="screenshots/03_meals_grid.png" width="230"> |

| Пребарување јадења | Детален рецепт | Рандом рецепт на денот |
|:---:|:---:|:---:|
| <img src="screenshots/04_meals_search.png" width="230"> | <img src="screenshots/05_meal_detail.png" width="230"> | <img src="screenshots/06_random_meal.png" width="230"> |
