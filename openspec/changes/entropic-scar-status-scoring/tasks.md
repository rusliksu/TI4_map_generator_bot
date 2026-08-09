## Общие ограничения

- Java 26 и существующий Maven build; новые runtime dependencies запрещены.
- В upstream PR входят только узкие Java source/test изменения; OpenSpec,
  Spec Kitty и Beads остаются локальными planning-артефактами.
- Не менять цену, список допустимых технологий или timing правил Entropic Scar.
- Не выполнять live deploy или перезапуск AsyncTI4.

## 0. Согласование

- [x] 0.1 Подтвердить scope, требования, дизайн и отсутствие live deploy
  - Проверка: одобрение Руслана в текущей Codex-задаче до реализации

## 1. Регрессионная защита и реализация

- [ ] 1.1 Добавить падающие unit-тесты канонической eligibility-проверки для доступного выбора, отсутствия оплаты, отсутствия технологии и отсутствия корабля
  - Интерфейсы: `Game` + `Player` + tile/unit state → assertions для `EntropicScarService.hasPendingTechnologyChoice(Game, Player)` и `EntropicScarService.getAvailableTechnologies(Game, Player)`
  - Проверка: `mvn -Dtest=EntropicScarServiceTest test` падает до production-изменения по ожидаемым сценариям
- [ ] 1.2 Реализовать `EntropicScarService` и перевести построение Scar-кнопок на единый результат eligibility
  - Интерфейсы: `src/main/java/ti4/service/tech/EntropicScarService.java` производит `List<String> getAvailableTechnologies(Game, Player)` и `boolean hasPendingTechnologyChoice(Game, Player)`; `StatusHelper.sendEntropicScarButtons(Game)` потребляет этот результат
  - Проверка: `mvn -Dtest=EntropicScarServiceTest test`
- [ ] 1.3 Добавить в `StatusHelper.beginScoring` guard, который не записывает `None` и не снимает scoring blockers при доступном Scar-выборе
  - Интерфейсы: пустой `scorables` + `EntropicScarService.hasPendingTechnologyChoice(Game, Player)` → сохранённая очередь и actionable reminder; остальные ветки без изменений
  - Проверка: focused regression test подтверждает guarded и прежний unguarded path

## 2. Проверка и подготовка upstream diff

- [ ] 2.1 Применить Spotless, выполнить focused/full релевантные Maven-тесты и проверить чистый diff относительно `upstream/master`
  - Интерфейсы: production/test patch → отдельный clean PR commit без planning-файлов
  - Проверка: `mvn spotless:apply`, `mvn test`, `git diff --check` и инвентаризация `git diff --name-only upstream/master`
