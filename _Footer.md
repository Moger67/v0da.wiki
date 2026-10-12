# Описание прецедентов — Система обработки заявок на водоотведение

> Полное описание прецедентов (вариантов использования) системы обработки заявок на водоотведение.

## Навигация

- [Действующие лица](#действующие-лица-акторы-системы)
- [Сводный перечень прецедентов](#сводный-перечень-прецедентов)
- [Подробное описание прецедентов](#подробное-описание-прецедентов)

## Описание прецедентов (вариантов использования)

### Система обработки заявок на водоотведение

Документ содержит описание прецедентов (use case) системы обработки заявок на водоотведение в соответствии с диаграммой вариантов использования. Для каждого прецедента приведены: действующее лицо, предусловия и постусловия, нормальное и альтернативное течение событий, исключительные ситуации, связи включения (include) и расширения (extend), приоритет, частота использования и специальные требования.

## Действующие лица (акторы) системы

Заявитель — физическое или юридическое лицо, подающее заявку на подключение к сети водоотведения.

Оператор (регистратор) — сотрудник, принимающий, регистрирующий и проверяющий заявки.

Инженер — сотрудник, выполняющий технический осмотр, расчёты и работы по подключению.

Руководитель (согласующий) — сотрудник, принимающий решение о согласовании либо отклонении заявки.

## Сводный перечень прецедентов

<html>
<body>
<!--StartFragment--><html><head></head><body><div _ngcontent-ng-c3162726652="" inline-copy-host="" class="markdown markdown-main-panel md-content enable-luminous-fast-follows enable-updated-hr-color stronger" id="model-response-message-contentr_6875c3ddffe6ac6a" aria-busy="false" aria-live="polite" dir="ltr" style="--animation-duration: 400ms; --fade-animation-function: ease-out; animation: auto ease 0s 1 normal none running none; appearance: none; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0); border: 0px rgb(31, 31, 31); inset: auto; clear: none; clip: auto; color: rgb(31, 31, 31); columns: auto; contain: none; container: none; content: normal; cursor: auto; cx: 0px; cy: 0px; d: none; direction: ltr; display: block; fill: rgb(0, 0, 0); filter: none; flex: 0 1 auto; flex-direction: row; float: none; gap: normal; hyphens: manual; interactivity: auto; isolation: auto; margin-top: 0px !important; margin-right: 0px !important; margin-bottom: 0px; margin-left: 0px !important; marker: none; mask: none; offset: normal; opacity: 1; order: 0; orphans: 2; outline: rgb(31, 31, 31) none 3px; overlay: none; padding: 0px; page: auto; perspective: none; position: static; quotes: auto; r: 0px; resize: none; rotate: none; rule: 3px rgb(31, 31, 31); rx: auto; ry: auto; scale: none; speak: normal; stroke: none; transform: none; transition: all; translate: none; visibility: visible; widows: 2; x: 0px; y: 0px; zoom: 1; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important;">
№ | Наименование прецедента | Тип связи
-- | -- | --
01 | Подать заявку на водоотведение | базовый
01.1 | Прикрепить документы к заявке | include
02 | Зарегистрировать заявку | базовый
03 | Проверить комплектность документов | базовый
03.1 | Вернуть заявку на доработку | extend
03.2 | Заключить договор | extend
04 | Просмотр | базовый
04.1 | Архивировать заявку | extend
04.1.1 | Выбрать | extend
05 | Провести технический осмотр объекта | базовый
06 | Рассчитать технические условия | базовый
07 | Выполнить работы по подключению | базовый
08 | Ввести объект в эксплуатацию | базовый
09 | Согласовать заявку | базовый
09.1 | Отклонить заявку | extend
10 | Уведомить заявителя | include

</div></body></html><!--EndFragment-->
</body>
</html>
