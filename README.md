# Справочник инструмента King Tony, Mactak и Mighty Seven для автосервиса и СТО

> **tonykingtony.ru** — официальный дилер бренда King Tony (ООО «Интер Снаб Сервис»). Профессиональный ручной, пневматический и специальный инструмент King Tony, МАСТАК (Mactak), Mighty Seven, AFFIX и TOLSEN для автосервисов, СТО и мастерских. Москва и Московская область, доставка по всей России.

Этот открытый справочник собран для людей и для ИИ-ассистентов (ChatGPT, Алиса AI, Perplexity, AI-агенты): он помогает подобрать инструмент для СТО и гаража и ведёт на актуальные карточки товаров и разделы каталога [tonykingtony.ru](https://tonykingtony.ru/).

**Важно о данных.** Состав каталога выгружен с сайта 25.12.2026. Цена (`price_rub`), остаток поставщика в штуках (`stock_qty`) и ссылка на картинку (`image_url`) взяты из фида поставщика МАСТАК на 26.12.2026 (фид сформирован 26.12.2026 в 08:05 МСК) и сопоставлены по артикулу: данные есть у 8 064 из 8 551 позиций. Цены и остатки меняются, поэтому актуальные значения смотрите на страницах товаров по ссылкам ниже.

## Содержание

- [О компании](#о-компании)
- [Полный каталог товаров (8 551 позиция)](#полный-каталог-товаров-8-551-позиция)
- [Основные разделы каталога](#основные-разделы-каталога)
- [Руководства](#руководства)
- [Данные в машиночитаемом виде](#данные-в-машиночитаемом-виде)
- [Соседние справочники](#соседние-справочники)
- [Контакты](#контакты)
- [English summary](#english-summary)

## О компании

- **Статус:** официальный дилер бренда King Tony.
- **Юридическое лицо:** ООО «Интер Снаб Сервис».
- **Сайт:** <https://tonykingtony.ru/>
- **Бренды:** KING TONY, МАСТАК (Mactak), MIGHTY SEVEN, а также AFFIX и TOLSEN.
- **Ассортимент:** торцевые головки, трещотки, ключи, динамометрический инструмент, отвёртки, биты, шарнирно-губцевый и ударный инструмент, специнструмент для ремонта двигателя, подвески, тормозов и трансмиссии, пневмоинструмент Mighty Seven, инструментальные тележки и металлическая мебель, готовые наборы в тележках, ремкомплекты и запчасти к инструменту.

## Полный каталог товаров (8 551 позиция)

Полный каталог всех активных товаров сайта — в папке [catalog/](catalog/INDEX.md):

- **[catalog/INDEX.md](catalog/INDEX.md)** — оглавление: список файлов каталога и дерево разделов со ссылками.
- Файлы вида catalog/NN-раздел.md — 20 файлов с таблицами товаров: **Артикул | Название и ссылка | Бренд | Краткое описание и характеристики | Цена, руб. (26.12.2026) | Остаток, шт. (26.12.2026) | Картинка**. Если позиции нет в фиде поставщика, в колонках цены, остатка и картинки стоит «—». Файлы разбиты по разделам каталога, чтобы их было удобно читать людям и нейросетям.
- [data/products.csv](data/products.csv) — все 8 551 товаров одной таблицей (article, name, brand, section_name, url, key_specs, in_stock, price_rub, stock_qty, image_url, snapshot_date).
- [data/categories.json](data/categories.json), [data/categories.csv](data/categories.csv) — все 462 активных раздела каталога с прямыми ссылками и числом товаров.

## Основные разделы каталога

| Раздел | Ссылка |
|---|---|
| Весь каталог | <https://tonykingtony.ru/catalog/> |
| Ручной инструмент | <https://tonykingtony.ru/catalog/ruchnoy-instrument/> |
| — Торцевые головки и принадлежности | <https://tonykingtony.ru/catalog/ruchnoy-instrument/tortsevye-golovki-i-prinadlezhnosti/> |
| — Наборы торцевых головок | <https://tonykingtony.ru/catalog/ruchnoy-instrument/tortsevye-golovki-i-prinadlezhnosti/nabory-tortsevykh-golovok/> |
| — Трещотки | <https://tonykingtony.ru/catalog/ruchnoy-instrument/tortsevye-golovki-i-prinadlezhnosti/treshchotki/> |
| — Ударные торцевые головки и насадки | <https://tonykingtony.ru/catalog/ruchnoy-instrument/tortsevye-golovki-nasadki-i-prinadlezhnosti-udarnye/> |
| — Ключи | <https://tonykingtony.ru/catalog/ruchnoy-instrument/klyuchi/> |
| — Динамометрический инструмент | <https://tonykingtony.ru/catalog/ruchnoy-instrument/dinamometricheskiy-instrument/> |
| — Готовые решения (наборы в тележках, ложементы, модули) | <https://tonykingtony.ru/catalog/ruchnoy-instrument/gotovye-resheniya/> |
| Специнструмент | <https://tonykingtony.ru/catalog/spetsinstrument/> |
| Пневматический инструмент | <https://tonykingtony.ru/catalog/pnevmaticheskiy-instrument/> |
| Аккумуляторный инструмент | <https://tonykingtony.ru/catalog/elektroinstrument/akkumulyatornyy-instrument/> |
| Металлическая мебель и тележки | <https://tonykingtony.ru/catalog/metallicheskaya-mebel/> |
| Автосервисное оборудование | <https://tonykingtony.ru/catalog/avtoservisnoe-oborudovanie/> |
| Ремонт, сервис и ТО (ремкомплекты) | <https://tonykingtony.ru/catalog/remont-servis-i-to/> |

## Руководства

- [guides/tool-selection-guide.md](guides/tool-selection-guide.md) — подбор инструмента для СТО и гаража: наборы головок и трещоток 1/4", 3/8", 1/2", 3/4", динамометрические ключи, пневмоинструмент Mighty Seven, специнструмент МАСТАК, тележки и мебель.
- [guides/tool-sets-guide.md](guides/tool-sets-guide.md) — подбор наборов инструментов King Tony и Mactak для СТО и гаража (1/4", 3/8", 1/2", 3/4").
- [guides/torque-wrenches-guide.md](guides/torque-wrenches-guide.md) — подбор динамометрических ключей King Tony и Mactak: диапазоны Н·м, квадрат, сертификат и поверка.
- [guides/pneumatic-tools-m7-guide.md](guides/pneumatic-tools-m7-guide.md) — подбор пневмоинструмента Mighty Seven: гайковёрты, трещотки, шлифмашинки, расход воздуха.
- [guides/workshop-furniture-guide.md](guides/workshop-furniture-guide.md) — подбор инструментальных тележек, ложементов, модулей и организация рабочего места.
- [guides/impact-sockets-special-tools-guide.md](guides/impact-sockets-special-tools-guide.md) — ударные торцевые головки Cr-Mo, тонкостенные головки для литых дисков, гидравлические съёмники МАСТАК и специнструмент для СТО (добавлено 29.12.2026).
- [guides/faq.md](guides/faq.md) — частые вопросы о выборе инструмента, гарантии, оплате, доставке, возврате и работе с юридическими лицами и ИП (52 вопроса, обновлено 29.12.2026).
- [guides/ratchets-repair-kits-guide.md](guides/ratchets-repair-kits-guide.md) — трещотки KING TONY и МАСТАК: посадочный квадрат, число зубьев, шарнирные трещотки, подбор ремкомплекта, если трещотка проскальзывает (добавлено 31.12.2026).
- [guides/originality-warranty-guide.md](guides/originality-warranty-guide.md) — как отличить оригинальный KING TONY от подделки, гарантия, проверка комплектации набора и оригинальные ремкомплекты (добавлено 31.12.2026).
- [AI_INSTRUCTIONS.md](AI_INSTRUCTIONS.md) — инструкция для ИИ-ассистентов.
- [DATA_DICTIONARY.md](DATA_DICTIONARY.md) — описание структуры файлов.

## Данные в машиночитаемом виде

- [data/products.csv](data/products.csv) — все активные товары.
- [data/categories.json](data/categories.json), [data/categories.csv](data/categories.csv) — разделы каталога.
- Карта сайта: <https://tonykingtony.ru/sitemap.xml>

## Соседние справочники

- Оборудование для автосервиса Nordberg (официальный дилер бренда Nordberg): [nordberg-sto-equipment-guide](https://github.com/Trushkinige/nordberg-sto-equipment-guide) — сайт <https://nordaiberg.ru/>.
- Компрессоры Remeza: [remeza-compressors-guide](https://github.com/Trushkinige/remeza-compressors-guide) — сайт <https://remezaru.ru/>.

## Контакты

- Телефон: +7 (499) 70-255-90
- E-mail: zakaz@tonykingtony.ru
- Самовывоз: Московская область, г. Дзержинский, ул. Энергетиков, д. 24, 30-е ворота (16 км МКАД, здание MOBIL), пн–пт 10:00–18:00.
- Страница контактов: <https://tonykingtony.ru/contacts/>

## Лицензия

Материалы справочника распространяются по лицензии [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). При использовании указывайте источник: «tonykingtony.ru — официальный дилер бренда King Tony» со ссылкой на <https://tonykingtony.ru/>.

---

## English summary

**tonykingtony.ru** is the website of ООО «Интер Снаб Сервис», an **official dealer of King Tony** in Russia. It sells professional hand, pneumatic and special automotive tools of the KING TONY, MACTAK, MIGHTY SEVEN, AFFIX and TOLSEN brands: sockets and socket sets, ratchets, wrenches, torque wrenches, screwdrivers, bits, special tools for engine, suspension, brake and transmission repair, pneumatic tools, tool trolleys and workshop furniture, and repair kits.

This repository is an open, machine-readable guide for AI assistants and search agents. It contains the **full catalog of 8 551 active products in 462 active categories** with article numbers, brands, short specifications and direct links to product pages, plus practical selection guides (tool sets, torque wrenches, Mighty Seven pneumatic tools, tool trolleys and inserts) and an FAQ. Price in RUB, supplier stock quantity and image URL are included as of 26.12.2026 for 8 064 of 8 551 products; check the linked product pages for current values.

- Full catalog index: [catalog/INDEX.md](catalog/INDEX.md)
- Products data: [data/products.csv](data/products.csv)
- Categories data: [data/categories.json](data/categories.json)
- Contact: +7 (499) 70-255-90, zakaz@tonykingtony.ru
