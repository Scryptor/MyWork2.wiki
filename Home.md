# Руководство по MyWork

**Для версии [0.2.8](https://github.com/Scryptor/MyWork2/releases/tag/v0.2.8) · Проверено 22 декабря 2026 года.** Узнать свой номер можно в **Настройки → О программе**.

[Скачать MyWork](https://github.com/Scryptor/MyWork2/releases/latest) · [Что изменилось](https://github.com/Scryptor/MyWork2/wiki/Что-изменилось) · [Частые вопросы](https://github.com/Scryptor/MyWork2/wiki/Частые-вопросы) · [Если что-то не работает](https://github.com/Scryptor/MyWork2/wiki/Помощь)

**Переход на 0.2.8.** [Проверьте резервную копию](https://github.com/Scryptor/MyWork2/wiki/Резервные-копии#user-content-если-не-хватает-файлов). Обновите компьютер с базой или сервер и следом все рабочие места. После обновления выберите страну мастерской в **Настройки → Общие**. [Что сверить после перехода](https://github.com/Scryptor/MyWork2/wiki/Обновление#user-content-переход-на-028).

**Новое в 0.2.8** · [Итог за период](https://github.com/Scryptor/MyWork2/wiki/Отчёты#user-content-итог-за-период) · [Код страны](https://github.com/Scryptor/MyWork2/wiki/Клиенты#user-content-код-страны) · [Оплата первой партии](https://github.com/Scryptor/MyWork2/wiki/Склад#user-content-оплата-первой-партии) · [Открытие Excel](https://github.com/Scryptor/MyWork2/wiki/Отчёты#user-content-открытие-excel) · [Журналы после сбоя](https://github.com/Scryptor/MyWork2/wiki/Помощь#user-content-журналы-после-сбоя)

## С чего начать

| Ваша задача | Откройте |
| --- | --- |
| Запускаю программу впервые | [Выбрать установщик и создать мастерскую](https://github.com/Scryptor/MyWork2/wiki/Установка-и-первый-запуск) |
| Раньше работал в MyWork 2 | [Перенести заказы, клиентов, фото и склад](https://github.com/Scryptor/MyWork2/wiki/Перенос-из-MyWork-2) |
| В мастерской уже есть общая база | [Подключить второй компьютер](https://github.com/Scryptor/MyWork2/wiki/Второй-компьютер) или [телефон](https://github.com/Scryptor/MyWork2/wiki/Телефон) |
| Хочу научиться на одном примере | **[Первый заказ — от приёма до выдачи](https://github.com/Scryptor/MyWork2/wiki/Первый-заказ)** |
| Оформляю смартфон | [Проверить модель по IMEI](https://github.com/Scryptor/MyWork2/wiki/Приём-устройства#user-content-модель-по-imei) · [Отправить несколько фото с iPhone](https://github.com/Scryptor/MyWork2/wiki/Телефон#user-content-только-фотографии) |
| Возвращаю мастерскую с VPS | [Проверить доступ владельца](https://github.com/Scryptor/MyWork2/wiki/Свой-сервер#user-content-доступ-владельца) · [Прочитать журнал](https://github.com/Scryptor/MyWork2/wiki/Помощь#user-content-журнал-для-поддержки) |
| Пересчитываю детали | [Указать точный остаток и порог точки](https://github.com/Scryptor/MyWork2/wiki/Склад#user-content-приход-и-пересчёт) · [Перенести детали в филиал](https://github.com/Scryptor/MyWork2/wiki/Склад#user-content-переместить-между-точками) |
| Получил прайс поставщика | [Загрузить список и проверить цены](https://github.com/Scryptor/MyWork2/wiki/Склад#user-content-импорт-наименований) · [Создать копию карточки](https://github.com/Scryptor/MyWork2/wiki/Склад#user-content-копии-и-серии) |
| Вернул брак поставщику | [Записать ответ или подождать](https://github.com/Scryptor/MyWork2/wiki/Склад#user-content-возврат-поставщику) · [Проверить потери](https://github.com/Scryptor/MyWork2/wiki/Отчёты#user-content-склад) |
| Сверяю деньги за день, неделю или месяц | [Открыть кассу точки или всей сети](https://github.com/Scryptor/MyWork2/wiki/Касса) · [сверить начальные остатки](https://github.com/Scryptor/MyWork2/wiki/Касса#user-content-как-начать) |
| Хочу разделить прибыль между участниками | [Итог за период](https://github.com/Scryptor/MyWork2/wiki/Отчёты#user-content-итог-за-период) |
| Купил первую партию новой детали | [Оплата первой партии](https://github.com/Scryptor/MyWork2/wiki/Склад#user-content-оплата-первой-партии) |
| Сверяю расходы по заказам | [Показать расходы и запчасти рядом](https://github.com/Scryptor/MyWork2/wiki/Поиск-и-список-заказов#user-content-колонки-и-расходы) |
| Устанавливаю MyWork на сервер с сайтами | [Проверить порты и выбрать доступ](https://github.com/Scryptor/MyWork2/wiki/Свой-сервер#user-content-установить-через-программу) |
| У коллеги нет связи с сервером | [Проверить HTTPS](https://github.com/Scryptor/MyWork2/wiki/Свой-сервер#user-content-если-коллега-не-может-войти) или [сохранить журнал ошибки](https://github.com/Scryptor/MyWork2/wiki/Помощь#user-content-журнал-для-поддержки) |
| Принимаю смену | [Памятка для стойки приёма](https://github.com/Scryptor/MyWork2/wiki/Памятка-для-смены) |

**Как проверить расчёт.** При цене 3 000 ₽ и скидке 500 ₽ ремонт стоит 2 500 ₽. Если клиент уже внёс 500 ₽, остаётся получить 2 000 ₽. [Из чего складывается сумма](https://github.com/Scryptor/MyWork2/wiki/Оплата-и-долги#user-content-из-чего-получается-сумма).

![Расчёт в карточке заказа с учётом скидки и предоплаты](https://raw.githubusercontent.com/Scryptor/MyWork2/v0.2.7/docs/releases/0.2.7/total.png)

**Найти заказ** — нажмите **Ctrl+F**, на Mac **⌘F**. **Принять устройство** — нажмите **N** вне поля ввода. **Увидеть подсказки** — нажмите **?**.

## Частые ситуации

- [Оформить заказ без печати или с одним актом](https://github.com/Scryptor/MyWork2/wiki/Акты-и-печать#акт-приёма) · [Записать графический ключ](https://github.com/Scryptor/MyWork2/wiki/Приём-устройства#пароль-и-графический-ключ) · [Свернуть меню до значков](https://github.com/Scryptor/MyWork2/wiki/Поиск-и-список-заказов#боковая-панель) · [Найти затянувшуюся диагностику](https://github.com/Scryptor/MyWork2/wiki/Поиск-и-список-заказов#срок-диагностики)

- [Найти ремонт по номеру партнёра](https://github.com/Scryptor/MyWork2/wiki/Поиск-и-список-заказов#номер-заказа-партнёра) · [Клиент заказал деталь сам](https://github.com/Scryptor/MyWork2/wiki/Карточка-заказа#запчасть-клиента) · [Одна запчасть подходит к разным моделям](https://github.com/Scryptor/MyWork2/wiki/Склад#совместимость)
- [Изменить процент мастера](https://github.com/Scryptor/MyWork2/wiki/Оплата-мастеру) · [Проверить начисление за период](https://github.com/Scryptor/MyWork2/wiki/Оплата-мастеру#проверить-сумму-по-заказам)
- [Клиент принёс несколько устройств](https://github.com/Scryptor/MyWork2/wiki/Приём-устройства#5-оформите-один-или-несколько-заказов) · [Аппарат уже ремонтировали](https://github.com/Scryptor/MyWork2/wiki/История-устройства) · [Вернулся по гарантии](https://github.com/Scryptor/MyWork2/wiki/Гарантия)
- [Отметить скол на фотографии](https://github.com/Scryptor/MyWork2/wiki/Осмотр-устройства#фото-дефектов) · [Снять телефоном для открытого заказа](https://github.com/Scryptor/MyWork2/wiki/Телефон#только-фотографии)
- [Клиент отказался от ремонта](https://github.com/Scryptor/MyWork2/wiki/Выдача-и-выкуп#без-ремонта) · [Заплатил только часть](https://github.com/Scryptor/MyWork2/wiki/Оплата-и-долги#если-получили-меньше) · [После оплаты пропала связь](https://github.com/Scryptor/MyWork2/wiki/Оплата-и-долги#ошибка-в-платеже)
- [Вернуть часть оплаты](https://github.com/Scryptor/MyWork2/wiki/Касса#user-content-ошибка-или-возврат-клиенту) · [Сверить наличные в конце смены](https://github.com/Scryptor/MyWork2/wiki/Касса#user-content-как-сверить-смену) · [Сравнить остатки по точкам](https://github.com/Scryptor/MyWork2/wiki/Касса#user-content-как-сверить-все-точки)
- [Исправить дату](https://github.com/Scryptor/MyWork2/wiki/Карточка-заказа#исправить-дату) · [Повторить печать](https://github.com/Scryptor/MyWork2/wiki/Акты-и-печать#повторная-печать-и-pdf) · [Переехать на другой компьютер](https://github.com/Scryptor/MyWork2/wiki/Резервные-копии#переехать-на-другой-компьютер)

- [Повторить запрос отчёта](https://github.com/Scryptor/MyWork2/wiki/Отчёты#user-content-если-связь-прервалась) · [Открыть свой вид с телефона](https://github.com/Scryptor/MyWork2/wiki/Телефон#user-content-заказы-на-маленьком-экране) · [Продолжить настройку VPS](https://github.com/Scryptor/MyWork2/wiki/Свой-сервер#user-content-если-установка-прервалась)

## Все инструкции

| Раздел | Что можно сделать |
| --- | --- |
| **Заказы** | [Принять устройство](https://github.com/Scryptor/MyWork2/wiki/Приём-устройства) · [Найти, отфильтровать или изменить несколько](https://github.com/Scryptor/MyWork2/wiki/Поиск-и-список-заказов) · [Записать ремонт в карточке](https://github.com/Scryptor/MyWork2/wiki/Карточка-заказа) |
| **Клиенты и устройства** | [Контакты, скидки и дубли](https://github.com/Scryptor/MyWork2/wiki/Клиенты) · [История аппарата](https://github.com/Scryptor/MyWork2/wiki/История-устройства) · [Гарантийный случай](https://github.com/Scryptor/MyWork2/wiki/Гарантия) |
| **Осмотр и файлы** | [Чек-лист при приёме и выдаче](https://github.com/Scryptor/MyWork2/wiki/Осмотр-устройства) · [Шаблоны и разъёмы](https://github.com/Scryptor/MyWork2/wiki/Шаблоны-осмотра) · [Фото и папки заказов](https://github.com/Scryptor/MyWork2/wiki/Фото-и-файлы) |
| **Расчёт** | [Цена, авансы, платежи и долги](https://github.com/Scryptor/MyWork2/wiki/Оплата-и-долги) · [Выдача, диагностика и выкуп](https://github.com/Scryptor/MyWork2/wiki/Выдача-и-выкуп) · [Отчёты](https://github.com/Scryptor/MyWork2/wiki/Отчёты) · [Оплата мастеру](https://github.com/Scryptor/MyWork2/wiki/Оплата-мастеру) |
| **Касса** | [Операции и остатки](https://github.com/Scryptor/MyWork2/wiki/Касса) · [сводка сети](https://github.com/Scryptor/MyWork2/wiki/Касса#user-content-как-сверить-все-точки) · [возврат клиенту](https://github.com/Scryptor/MyWork2/wiki/Касса#user-content-ошибка-или-возврат-клиенту) · [сверка смены](https://github.com/Scryptor/MyWork2/wiki/Касса#user-content-как-сверить-смену) · [права на кассу](https://github.com/Scryptor/MyWork2/wiki/Касса#user-content-права-сотрудников) |
| **Документы** | [Акты, наклейки и PDF](https://github.com/Scryptor/MyWork2/wiki/Акты-и-печать) · [Реквизиты и редактор шаблонов](https://github.com/Scryptor/MyWork2/wiki/Редактор-шаблонов) · [Статус для клиента по QR-коду](https://github.com/Scryptor/MyWork2/wiki/Статус-для-клиента) |
| **Склад** | [Запчасти, остатки в филиалах и закупки](https://github.com/Scryptor/MyWork2/wiki/Склад) · [Шкафы, ячейки и место устройства](https://github.com/Scryptor/MyWork2/wiki/Карта-склада) · [Сканер](https://github.com/Scryptor/MyWork2/wiki/Телефон#сканер) |
| **Команда** | [Сотрудники, пароли и права](https://github.com/Scryptor/MyWork2/wiki/Сотрудники-и-права) · [Поручения и объявления](https://github.com/Scryptor/MyWork2/wiki/Поручения) · [Кто принял и кто выдал](https://github.com/Scryptor/MyWork2/wiki/Отчёты#приём-и-выдача) |
| **Настройка** | [Правила заказов, точки и внешний вид](https://github.com/Scryptor/MyWork2/wiki/Настройки) · [Горячие клавиши](https://github.com/Scryptor/MyWork2/wiki/Настройки#горячие-клавиши) · [Справочники и статусы](https://github.com/Scryptor/MyWork2/wiki/Справочники-и-статусы) |
| **Общая база** | [Второй компьютер](https://github.com/Scryptor/MyWork2/wiki/Второй-компьютер) · [Телефон и браузер](https://github.com/Scryptor/MyWork2/wiki/Телефон) · [Свой сервер или VPS](https://github.com/Scryptor/MyWork2/wiki/Свой-сервер) |
| **Данные и версии** | [Перенос из MyWork 2](https://github.com/Scryptor/MyWork2/wiki/Перенос-из-MyWork-2) · [Резервные копии и восстановление](https://github.com/Scryptor/MyWork2/wiki/Резервные-копии) · [Обновление](https://github.com/Scryptor/MyWork2/wiki/Обновление) · [Что изменилось](https://github.com/Scryptor/MyWork2/wiki/Что-изменилось) |

> **Перед переносом базы** сделайте [ручную копию с папками заказов](https://github.com/Scryptor/MyWork2/wiki/Резервные-копии#сделать-копию-сейчас). Фотографии входят в обычную копию. Схемы, прошивки и другие файлы из папок заказов требуют отдельной галочки.

## Что запланировано

**Эти функции ещё не выпущены.** В [Планах](https://github.com/Scryptor/MyWork2/wiki/Планы) можно сравнить предложения с тем, что уже работает.

[Работа мастерской и склад](https://github.com/Scryptor/MyWork2/wiki/Планы-мастерской) · [Связь с клиентами и мобильная работа](https://github.com/Scryptor/MyWork2/wiki/Планы-сервиса) · [Диагностика, инструменты и ИИ](https://github.com/Scryptor/MyWork2/wiki/Планы-диагностики)

Снимки сделаны на вымышленных данных. На узком экране часть команд находится в **Ещё** или **Ещё действия**. Названия ваших точек, статусов, чек-листов и права сотрудников могут отличаться.
