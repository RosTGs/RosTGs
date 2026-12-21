<p align="center">
  <img src="assets/lilith-workshop.png" width="100%" alt="RosTGs — мастерская идей. Лилит у чертёжного стола: код, игры, автоматизация.">
</p>

<p align="center"><a href="#экспонат-01--helltaker--лилит">Игры</a> · <a href="#экспонат-02--стрим-становится-частью-игры">Unreal Engine</a> · <a href="#экспонат-03--персонаж-на-рабочем-столе">Персонажи</a> · <a href="#экспонат-04--лицедей-рисунок-обретает-движение">2D-анимация</a> · <a href="https://github.com/RosTGs?tab=repositories">Все репозитории ↗</a></p>

> **Лилит, проводник по мастерской:** «Привет! Здесь идеи превращаются в игровые истории, инструменты и маленьких живых персонажей. Давай покажу свежие работы и любимые проекты поближе».

<img src="assets/route.svg" width="100%" alt="Маршрут Лилит: идея → прототип → проверка → готовый проект.">

### Свежие работы · Декабрь 2026

> **Лилит:** «Декабрьская мастерская пополнилась пекарней, курьерским маршрутом и конструктором ботов. Выбирай готовую игру или собирай свой сценарий — рядом оставила ссылки на запуск. А ниже покажу кооператив и инструменты Enshrouded».

| Проект | Что попробовать | Начать |
| --- | --- | --- |
| **Круассановый кликер** | Зимняя пекарня: 12 производителей, 9 разовых улучшений и отдельные магазины. Готовые Windows-сборки в редакциях Blueprint и C++. | [Скачать игру →](https://github.com/RosTGs/croissant-clicker/releases) · [Проект →](https://github.com/RosTGs/croissant-clicker) |
| **Курьер по крышам** | Забрать посылку и доставить её за 90 секунд. Две Windows-сборки с одним маршрутом: Blueprint и C++. | [Скачать игру →](https://github.com/RosTGs/advent-09-rooftop-courier/releases) · [Управление →](https://github.com/RosTGs/advent-09-rooftop-courier) |
| **BotFlow Studio** | Собрать сценарий Telegram-бота из узлов, проверить варианты оплаты в песочнице и экспортировать JSON. | [Исходники и пример →](https://github.com/RosTGs/botflow-studio/releases/tag/v1.0.0) · [Первый запуск →](https://github.com/RosTGs/botflow-studio) |

<details>
<summary><b>Лилит показывает каталог зимней пекарни</b></summary>

![Каталог Круассанового кликера — интерфейс Blueprint-редакции](https://raw.githubusercontent.com/RosTGs/croissant-clicker/main/Design/Atelier/Preview/Blueprint-catalog.jpg)

</details>

<a href="https://github.com/RosTGs/ancestors-coop"><img src="assets/ancestors-coop.svg" width="100%" alt="Ancestors Co-op — экспериментальный кооператив до четырёх игроков. Сборка для технических испытаний."></a>

**Ancestors Co-op.** Игроки управляют разными приматами одного клана. По журналу проекта четыре экземпляра игры прошли сетевые испытания на одном ПК; проверка Steam между двумя компьютерами и полное прохождение остаются этапами разработки. Для запуска нужны собственная Steam-копия игры и сборка из исходников.

[Подготовить кооператив →](https://github.com/RosTGs/ancestors-coop/blob/main/GUIDE.md) · [Журнал проверок →](https://github.com/RosTGs/ancestors-coop/blob/main/VALIDATION.md)

<a href="https://github.com/RosTGs/enshrouded-center"><img src="assets/enshrouded-center.svg" width="100%" alt="Enshrouded Center — локальный центр инструментов для Windows: мастерская, рыбалка и свой сервер."></a>

**Enshrouded Center.** Локальное приложение объединяет мастерскую оружия, предметы, рыбалку и серверные инструменты. Первое знакомство — через «Рыбацкий привал · демо» на рабочем столе. Игровые режимы требуют совместимых файлов и настроенных интеграций; карточки реестра помогают выбрать и подключить нужные модули.

<details>
<summary><b>Лилит показывает демопанель рыбалки</b></summary>

![Демопанель рыбалки Enshrouded Center: наживка, режим и дальность заброса](https://raw.githubusercontent.com/RosTGs/enshrouded-center/main/docs/fishing-demo.png)

</details>

[Открыть центр и быстрый старт →](https://github.com/RosTGs/enshrouded-center) · [Подключить модули →](https://github.com/RosTGs/enshrouded-center/blob/main/docs/setup.md)

### Экспонат 01 · Helltaker · Лилит

> **Лилит:** «А здесь я сама в главной роли! Свой образ, танец в ритме музыки и история на русском. Загляни в галерею — там мой мир в деталях».

<a href="https://github.com/RosTGs/helltaker-lilith"><img src="assets/helltaker-lilith.svg" width="100%" alt="Helltaker · Лилит — мод с персонажем, танцевальной анимацией и русской историей."></a>

<p align="center"><a href="https://github.com/RosTGs/helltaker-lilith/blob/main/docs/GALLERY.md"><img src="https://raw.githubusercontent.com/RosTGs/helltaker-lilith/main/docs/images/lilith-dance.png" width="420" alt="Лилит танцует среди адских колонн — иллюстрация проекта"></a></p>

[Галерея и история →](https://github.com/RosTGs/helltaker-lilith/blob/main/docs/GALLERY.md) · [Скачать релиз →](https://github.com/RosTGs/helltaker-lilith/releases/latest)

### Экспонат 02 · Стрим становится частью игры

> **Лилит:** «Смотри на цепочку: событие зрителя → Blueprint → действие в игре. DonationAlerts связывает трансляцию с игровым миром. Автор игры выбирает, как именно мир отреагирует».

<a href="https://github.com/RosTGs/DonationAlertsPluginUE5"><img src="assets/DonationAlertsPluginUE5.svg" width="100%" alt="DonationAlerts для Unreal Engine — интеграция событий трансляции с игровыми сценариями."></a>

<img src="assets/stream-flow.svg" width="100%" alt="Схема: зритель отправляет событие, подсистема получает его, Blueprint запускает игровое действие.">

[Открыть плагин →](https://github.com/RosTGs/DonationAlertsPluginUE5) · [Подключить интеграции →](https://github.com/RosTGs/DonationAlertsPluginUE5/blob/main/Docs/Integrations.md)

### Экспонат 03 · Персонаж на рабочем столе

> **Лилит:** «Знакомься, Вовка! Лист кадров превращается в движения и эмоции, а готовый пакет — в питомца Codex. Люблю, когда у рабочего пространства появляется характер».

<a href="https://github.com/RosTGs/vovka-pet"><img src="assets/vovka-pet.svg" width="100%" alt="Вовка — анимированный питомец Codex с движениями и эмоциями."></a>

<details>
<summary><b>Лилит показывает лист движений Вовки</b></summary>

![Кадры движений и эмоций Вовки](https://raw.githubusercontent.com/RosTGs/vovka-pet/main/preview.png)

</details>

[Забрать питомца →](https://github.com/RosTGs/vovka-pet)

### Экспонат 04 · Лицедей: рисунок обретает движение

> **Лилит** — «Открой модель „Посох дождя“ и выбери **Анимация → Клипы → 13 · Ладонь и кулак**. Нажми ▶ и следи за рукой с часами. На отметке 1,70 с Ростислав раскрывает ладонь, а на 5,10 с снова сжимает кулак. Попробуй поймать оба момента на паузе!»

<a href="https://github.com/RosTGs/litsedey"><img src="assets/litsedey.svg" width="100%" alt="Лицедей 0.8.0 — редактор 2D-персонажей для анимации и VTuber-эфиров с выводом в OBS."></a>

**Лицедей 0.8.0** запускается из исходников на macOS с Python 3.11. В стартовой модели можно редактировать 247 слоёв, 69 параметров и 13 клипов. Для знакомства хватит клавиатуры. Использование портрета автора в рекламе и выступлениях согласуется отдельно.

<details>
<summary><b>Посмотреть «Ладонь и кулак» · 8 секунд</b></summary>

![Ростислав машет рукой и наклоняет посох. Слева вид в рост, справа крупный план лица.](https://raw.githubusercontent.com/RosTGs/litsedey/main/media/rain-demo.gif)

[Разобрать жест по кадрам →](https://github.com/RosTGs/litsedey/blob/main/docs/RAINKEEPER.md) · [Открыть видео MP4 →](https://github.com/RosTGs/litsedey/blob/main/media/rain-test.mp4)

</details>

[Установка на Mac →](https://github.com/RosTGs/litsedey/blob/main/docs/INSTALL.md) · [Первые шаги →](https://github.com/RosTGs/litsedey/blob/main/docs/FIRST-STEPS.md) · [Редактируемая модель →](https://github.com/RosTGs/litsedey/blob/main/examples/Rainkeeper.l2dstudio.zip) · [Команды MCP →](https://github.com/RosTGs/litsedey/blob/main/MCP-RU.md)

### На полях чертежа

> **Лилит:** «Здесь — свежий снимок публичной мастерской. За каждой карточкой лежит проект: открывай, рассматривай и пробуй».

<img src="assets/workshop.svg" width="100%" alt="Сводка публичных репозиториев RosTGs: проекты, звёзды и основные языки.">

<p align="center"><sub>Чертёж ведёт RosTGs · Экскурсию проводит Лилит · Карточки на основе <a href="https://github.com/tryshyzov/readme-cards">readme-cards</a> · <a href="DESIGN.md">Устройство оформления</a></sub></p>
