<img src="assets/hero-ru.svg" alt="MrKreet1: боты и автоматизация, сайты, сервисы на Python и расчёты" width="100%">

**Русский** / [English](README.en.md)

Делаю ботов и автоматизацию на n8n и в Telegram, собираю многоязычные сайты, пишу веб-сервисы на FastAPI и Streamlit, ищу аномалии в данных и автоматизирую расчёты на Linux-серверах. На этой странице девять проектов.

<p align="center"><a href="#боты-и-автоматизация">Боты</a> · <a href="#сайты">Сайты</a> · <a href="#сервисы-и-данные">Сервисы</a> · <a href="#расчёты">Расчёты</a> · <a href="#стек">Стек</a></p>

## Боты и автоматизация

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/neuro-tests.svg" alt="Тест на телефоне, сообщение с итогом и бланк для печати" width="100%">
<h3>Тесты для приёма у невролога</h3>
<p>Пациент сканирует QR-код и проходит тест на телефоне. Баллы считаются сами, врач получает итог в Telegram и бланк PDF. Семь шкал на трёх языках.</p>
<img src="assets/icons/n8n-icon.svg" height="26" alt="n8n" title="n8n"> <img src="assets/icons/telegram.svg" height="26" alt="Telegram" title="Telegram"> <img src="assets/icons/postgres.svg" height="26" alt="PostgreSQL" title="PostgreSQL"> <img src="assets/icons/nodejs.svg" height="26" alt="Node.js" title="Node.js">
<br><sub>Внутренний проект клиники, код закрыт.</sub>
</td>
<td width="50%" valign="top">
<img src="assets/monitoring.svg" alt="Серверы с индикаторами, график нагрузки и оповещение" width="100%">
<h3>Мониторинг сервера в Telegram</h3>
<p>Zabbix следит за сервером клиники, оповещения приходят в Telegram.</p>
<img src="assets/icons/zabbix.svg" height="26" alt="Zabbix" title="Zabbix"> <img src="assets/icons/telegram.svg" height="26" alt="Telegram" title="Telegram">
<br><sub>Внутренний проект клиники, код закрыт.</sub>
</td>
</tr>
</table>

## Сайты

<table>
<tr>
<td width="50%" valign="middle">
<a href="https://github.com/MrKreet1/umai-clinic-site-v4"><img src="assets/website.svg" alt="Буквы Я, Ә и A: три языка сайта" width="100%"></a>
</td>
<td width="50%" valign="middle">
<h3><a href="https://github.com/MrKreet1/umai-clinic-site-v4">Сайт медцентра</a></h3>
<p>Три языка, 14 направлений, запись через WhatsApp.</p>
<img src="assets/icons/html-5.svg" height="26" alt="HTML" title="HTML"> <img src="assets/icons/css.svg" height="26" alt="CSS" title="CSS"> <img src="assets/icons/javascript.svg" height="26" alt="JavaScript" title="JavaScript">
</td>
</tr>
</table>

## Сервисы и данные

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MrKreet1/orca-web"><img src="assets/orca-web.svg" alt="Очередь задач и график нагрузки" width="100%"></a>
<h3><a href="https://github.com/MrKreet1/orca-web">ORCA Web</a></h3>
<p>Панель для запуска расчётов на VPS: очередь задач, live-логи, графики CPU и RAM, роли пользователей.</p>
<img src="assets/icons/fastapi.svg" height="26" alt="FastAPI" title="FastAPI"> <img src="assets/icons/sqlalchemy.svg" height="26" alt="SQLAlchemy" title="SQLAlchemy"> <img src="assets/icons/sqlite.svg" height="26" alt="SQLite" title="SQLite">
</td>
<td width="50%" valign="top">
<a href="https://github.com/MrKreet1/orca-cluster-service"><img src="assets/cluster-service.svg" alt="Перебор параметров с отмеченной лучшей точкой" width="100%"></a>
<h3><a href="https://github.com/MrKreet1/orca-cluster-service">ORCA Cluster Service</a></h3>
<p>Серии расчётов в контейнере. Сохраняет частичный прогресс и тестируется без самой ORCA.</p>
<img src="assets/icons/python.svg" height="26" alt="Python" title="Python"> <img src="assets/icons/docker.svg" height="26" alt="Docker" title="Docker">
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MrKreet1/accounting-anomalies"><img src="assets/anomalies.svg" alt="Облако обычных операций и три отмеченных выброса" width="100%"></a>
<h3><a href="https://github.com/MrKreet1/accounting-anomalies">Поиск аномалий в бухгалтерии</a></h3>
<p>Находит подозрительные операции правилами и Isolation Forest и объясняет каждое срабатывание.</p>
<img src="assets/icons/fastapi.svg" height="26" alt="FastAPI" title="FastAPI"> <img src="assets/icons/streamlit.svg" height="26" alt="Streamlit" title="Streamlit"> <img src="assets/icons/scikitlearn.svg" height="26" alt="scikit-learn" title="scikit-learn"> <img src="assets/icons/postgres.svg" height="26" alt="PostgreSQL" title="PostgreSQL">
</td>
<td width="50%" valign="top">
<a href="https://github.com/MrKreet1/accounting-document-matching"><img src="assets/documents.svg" alt="Операции, сопоставленные с документом, одна без пары" width="100%"></a>
<h3><a href="https://github.com/MrKreet1/accounting-document-matching">Сверка первичных документов</a></h3>
<p>Сопоставляет операции с документами: читает PDF и сканы, распознаёт текст, оценивает риск.</p>
<img src="assets/icons/streamlit.svg" height="26" alt="Streamlit" title="Streamlit"> <img src="assets/icons/pandas-icon.svg" height="26" alt="pandas" title="pandas"> <img src="assets/icons/scikitlearn.svg" height="26" alt="scikit-learn" title="scikit-learn"> <kbd>Tesseract</kbd>
</td>
</tr>
</table>

## Расчёты

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MrKreet1/b6-r2scan-pbe0-screening"><img src="assets/b6.svg" alt="252 расчёта, 10 финальных, одна лучшая структура" width="100%"></a>
<h3><a href="https://github.com/MrKreet1/b6-r2scan-pbe0-screening">Кластер B6</a></h3>
<p>252 расчёта в скрининге, 10 финальных, проверка частот.</p>
<img src="assets/icons/python.svg" height="26" alt="Python" title="Python"> <img src="assets/icons/bash.svg" height="26" alt="Bash" title="Bash"> <kbd>ORCA 6.1</kbd>
</td>
<td width="50%" valign="top">
<a href="https://github.com/MrKreet1/b12-pbe0-geometry-scan"><img src="assets/b12.svg" alt="Рассчитанная геометрия кластера B12" width="100%"></a>
<h3><a href="https://github.com/MrKreet1/b12-pbe0-geometry-scan">Кластер B12</a></h3>
<p>13 типов стартовых геометрий, проверка частот. Результаты предварительные.</p>
<img src="assets/icons/python.svg" height="26" alt="Python" title="Python"> <img src="assets/icons/bash.svg" height="26" alt="Bash" title="Bash"> <kbd>ORCA 6.1</kbd>
</td>
</tr>
</table>

## Стек

<p><b>Языки</b><br>
<img src="assets/icons/python.svg" height="30" alt="Python" title="Python"> <img src="assets/icons/javascript.svg" height="30" alt="JavaScript" title="JavaScript"> <img src="assets/icons/html-5.svg" height="30" alt="HTML" title="HTML"> <img src="assets/icons/css.svg" height="30" alt="CSS" title="CSS"> <img src="assets/icons/bash.svg" height="30" alt="Bash" title="Bash"><br>
<sub>Python · JavaScript · HTML · CSS · Bash</sub></p>

<p><b>Веб</b><br>
<img src="assets/icons/fastapi.svg" height="30" alt="FastAPI" title="FastAPI"> <img src="assets/icons/sqlalchemy.svg" height="30" alt="SQLAlchemy" title="SQLAlchemy"> <img src="assets/icons/jinja.svg" height="30" alt="Jinja2" title="Jinja2"> <img src="assets/icons/streamlit.svg" height="30" alt="Streamlit" title="Streamlit"><br>
<sub>FastAPI · SQLAlchemy · Jinja2 · Streamlit</sub></p>

<p><b>Автоматизация</b><br>
<img src="assets/icons/n8n-icon.svg" height="30" alt="n8n" title="n8n"> <img src="assets/icons/telegram.svg" height="30" alt="Telegram" title="Telegram"> <img src="assets/icons/zabbix.svg" height="30" alt="Zabbix" title="Zabbix"><br>
<sub>n8n · Telegram · Zabbix</sub></p>

<p><b>Данные</b><br>
<img src="assets/icons/pandas-icon.svg" height="30" alt="pandas" title="pandas"> <img src="assets/icons/scikitlearn.svg" height="30" alt="scikit-learn" title="scikit-learn"> <img src="assets/icons/postgres.svg" height="30" alt="PostgreSQL" title="PostgreSQL"> <img src="assets/icons/sqlite.svg" height="30" alt="SQLite" title="SQLite"><br>
<sub>pandas · scikit-learn · PostgreSQL · SQLite</sub></p>

<p><b>Инфраструктура</b><br>
<img src="assets/icons/docker.svg" height="30" alt="Docker" title="Docker"> <img src="assets/icons/linux-tux.svg" height="30" alt="Linux VPS" title="Linux VPS"> <img src="assets/icons/github-actions.svg" height="30" alt="GitHub Actions" title="GitHub Actions"><br>
<sub>Docker · Linux VPS · GitHub Actions</sub></p>

<sub>Названия и логотипы продуктов принадлежат их владельцам.</sub>
