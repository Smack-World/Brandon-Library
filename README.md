# Brandon Library

## Актуальная версия: Brandon Library v4.4 · Latest: v4.4

- **Открыть онлайн / Open Online:** https://smack-world.github.io/Brandon-Library/brandon-library-v4/
- **Скачать для оффлайна / Download Offline (Latest Release):** https://github.com/Smack-World/Brandon-Library/releases/latest

**RU.** Актуальная автономная сборка конструктора промтов и персонажей (работает в любом браузере, онлайн и полностью оффлайн, подходит для любого генератора изображений — ComfyUI, SwarmUI и др.).
- Единый рабочий стол конструктора, дерево категорий и сегментов, удобная сортировка порядка блоков промта.
- Поддержка внешних каталогов поз и материалов, экспорт/импорт персонажей в JSON и сохранение собственных сборок.
- Безопасный сброс к базовым настройкам и откат удалений (Undo), адаптация под ПК, планшет и смартфон.

**EN.** Latest standalone prompt & character builder (runs in any browser, online or fully offline, compatible with any image generator — ComfyUI, SwarmUI, etc.).
- Unified workbench, category/segment tree, and flexible prompt block ordering.
- External pose/reference catalog links, JSON character import/export, and custom standalone saves.
- Safe reset-to-defaults with Undo protection, responsive across desktop, tablet, and mobile.

| ПК · Desktop (`v4.4`) | Смартфон · Mobile (`v4.4`) |
|---|---|
| ![Brandon Library v4.4 — ПК](brandon-library-v4/screenshots/v44-desktop-tree.png) | ![Brandon Library v4.4 — смартфон](brandon-library-v4/screenshots/v44-mobile.png) |

---

## Предыдущая версия: Brandon Library v3 (Editable Edition) · Previous: v3

**RU.** Редактируемая версия библиотеки: **113 персонажей** (все 112 из оригинальной Brandon Library + LGB-Sufixese). Открыть онлайн: https://smack-world.github.io/Brandon-Library/brandon-library-v3/ · файл для скачивания: [`brandon-library-v3/Brandon-Library-v3.html`](brandon-library-v3/Brandon-Library-v3.html). Оригинальные сборки остались на своих местах.

- Языки интерфейса **RU / EN / 中文** (переключатель в шапке).
- Режим **«Настройка шаблона»**: блоки перетаскиваются и растягиваются левой кнопкой мыши по сетке из 12 колонок; **режим ПК** и **адаптация под смартфон**.
- Шаблоны каждой подгруппы (позы, ракурсы, эмоции, обёртки) сохраняются и загружаются в JSON; нумерация `0001+`; превью-картинка привязывается к номеру шаблона.
- **Свои подгруппы персонажей** (например, «Мультяшки») с откатом удаления ↶; персонажи удалённой подгруппы попадают в «Без группы».
- **4 режима «Персонажи / JSON»**: ленивый режим для нейросетей (готовый шаблон + инструкция), экспорт существующего персонажа для правки, ручное создание, выборочный экспорт отмеченных персонажей.
- Ветка **«Без сегментов»** для цельных промтов (по умолчанию «Только оригинал»).
- Обёртки **«До промта»** и **«После промта»** с заготовками под чаршиты.
- 5 тем + свои цвета, эффекты и фоновое фото; 6 шрифтов + загрузка своих; экспорт/импорт настроек и **«Скачать готовый HTML со своими настройками»**.
- Подходит для любого генератора изображений.

| ПК · Desktop | Смартфон · Mobile |
|---|---|
| ![Brandon Library v3 — ПК](brandon-library-v3/screenshots/v3-desktop.png) | ![Brandon Library v3 — смартфон](brandon-library-v3/screenshots/v3-mobile.png) |

**EN.** Editable edition of the library with **113 characters** (all 112 from the original Brandon Library + LGB-Sufixese). Live: https://smack-world.github.io/Brandon-Library/brandon-library-v3/ · download: [`brandon-library-v3/Brandon-Library-v3.html`](brandon-library-v3/Brandon-Library-v3.html). The original editions stay where they were.

- UI languages **RU / EN / 中文**.
- **Template editing mode**: drag and resize blocks with the left mouse button on a 12-column grid; **PC mode** and **mobile adaptation**.
- Per-subgroup templates (poses, angles, emotions, wrappers) saved/loaded as JSON; `0001+` numbering; preview images bound to a template number.
- **Custom character subgroups** with Undo ↶ for deletion (their characters move to "No group").
- **4 "Characters / JSON" modes**: lazy mode for LLMs (template + instructions), export an existing character for editing, manual creation, selective export of checked characters.
- **"No segments"** branch for whole prompts ("Original only" by default).
- **"Before prompt"** and **"After prompt"** wrappers with character-sheet presets.
- 5 themes + custom colors, effects and background photo; 6 fonts + your own; settings export/import and **"Download finished HTML with your settings"**.
- Works with any image generator.

---

**Творческий эксперимент: библиотека промтов для необычных персонажей.**

Это два готовых каталога, которые открываются прямо в браузере, без установки и без интернета. В каждом по 112 персонажей. Из них можно собрать свой промт для генерации картинок: выбрать героя, позу, план, эмоцию, а затем скопировать готовый текст.

## Что здесь лежит

| Сборка | Чьи промты | Что внутри |
|---|---|---|
| **Brandon Library** | человека | Промты автора и его «индивидуальный язык»: повторяющиеся сегменты, материалы и эффекты. Жирным выделено то, что в том же стиле дописал Grok Bot. |
| **Grok Bot edition** · «Креативная волна» | бота | Персонажи, которых придумал Grok Bot в том же духе: необычные материалы, странные детали, живые эмоции. |

## Для кого

Для тех, кому трудно придумать персонажа с нуля. Вы берёте готовые «детали» (глаза, волосы, одежду, эффекты) и собираете из них что-то неожиданное. Можно перемешать части разных героев.

## Как открыть

**Самый простой способ.** Откройте страницу: https://smack-world.github.io/Brandon-Library/ и выберите сборку.

**Если хочется иметь у себя.**
1. Нажмите зелёную кнопку **Code**, затем **Download ZIP**.
2. Распакуйте архив.
3. Откройте папку `brandon-library` или `grokbot-edition` и дважды щёлкните файл `index.html`. Он откроется в браузере.

## Как пользоваться

1. Слева выберите персонажа. Можно искать по имени, материалу или эффекту.
2. Справа вы увидите его описание по частям: имя, лицо, волосы, одежда и так далее. У каждой части есть кнопка копирования.
3. Нажмите **«Конструктор»**. В нём выберите персонажа, **план и ракурс**, **позу** и **эмоцию**. Готовый промт появится справа.
4. Кнопка **«Смешать»** заменит части на случайные от других героев. Замочек закрепляет часть, чтобы она не менялась.
5. Нажмите **«Скопировать промт»** и вставьте текст в свою программу для картинок.

Подсказки есть почти у каждой кнопки: наведите курсор, и она объяснит, что делает.

## Кнопки «Загрузить», «Добавить», «Сохранить»

- **Загрузить** заменяет текущий список персонажей тем файлом, который вы выбрали.
- **Добавить** подмешивает персонажей из выбранных файлов к тем, что уже есть. Повторы пропускаются.
- **Сохранить** скачивает всё, что у вас сейчас в списке, одним файлом. Туда попадают и добавленные вами герои.

Так можно собрать свою библиотеку. Пустые шаблоны персонажа лежат в папке `templates`: заполните один и нажмите «Добавить».

## Что такое Spicy

В обеих сборках есть режим **Spicy**. Он нужен для взрослых версий описаний, но GitHub не разрешает откровенный контент. Поэтому поля Spicy здесь **намеренно пустые**: сами поля и переключатель на месте, а текста в них нет. Режим «Обычный» работает как есть. Если захотите, впишите в Spicy-поля своё: форма «Свой персонаж» умеет и это. Что вы пишете у себя на компьютере, остаётся у вас.

## Можно ли пользоваться

Да, это бесплатно. Берите, пробуйте, меняйте под себя и делитесь с друзьями.

## Сообщество

Идеи, вопросы и свои находки обсуждаем в Telegram: [@cozy_comm_comfyui](https://t.me/cozy_comm_comfyui)
