## ADDED Requirements

### Requirement: Решение по цели ожидает оплачиваемый выбор Entropic Scar
При начале подсчёта очков система MUST не записывать `None` и не удалять игрока
из очереди публичного scoring, пока у игрока есть оплачиваемый неразрешённый
выбор faction technology через Entropic Scar.

#### Scenario: Технология Scar открывает публичную цель
- **WHEN** у игрока есть корабль в Entropic Scar, допустимая неизученная faction technology и легальный способ оплаты, но текущий список scoreable objectives пуст
- **THEN** система сохраняет решение по публичной цели открытым до разрешения выбора Scar

#### Scenario: Игрок получает технологию и скорит цель
- **WHEN** игрок разрешает выбор Scar и полученная технология делает публичную цель легальной
- **THEN** штатные scoring controls позволяют набрать эту цель

### Requirement: Автоматический no-score сохраняется без значимого выбора
Система SHALL сохранять прежнее автоматическое no-score поведение, если игрок
не может выполнить выбор технологии Entropic Scar.

#### Scenario: Нет способа оплаты
- **WHEN** у игрока нет strategy token и готового Scepter of Emelpar
- **THEN** пустой список scoreable objectives приводит к штатной записи no-score

#### Scenario: Нет допустимой технологии
- **WHEN** у игрока не осталось допустимых неизученных faction technologies
- **THEN** пустой список scoreable objectives приводит к штатной записи no-score

#### Scenario: Нет корабля в подходящей системе
- **WHEN** у игрока нет корабля в Entropic Scar или поддерживаемой Aurelion-системе
- **THEN** пустой список scoreable objectives приводит к штатной записи no-score

### Requirement: Eligibility используется единообразно
Система MUST применять одну и ту же каноническую проверку доступности выбора
Scar для scoring guard и для предложения technology buttons.

#### Scenario: Twilight's Fall и исключённые технологии
- **WHEN** система вычисляет доступные технологии Scar с учётом режима Twilight's Fall, уже изученных технологий и исключений `vax`/`vay`
- **THEN** scoring guard и набор предлагаемых технологий основаны на одинаковом результате
