# HLTV – Counter-Strike 2 eSport Data and Tournament Platform

## 1. Информация за автора

* **Име:** Стоян Стоянов
* **Факултетен номер:** 2401321037
* **Тема:** HLTV

## 2. Описание на проекта

Проектът представлява модел на релационна база данни,
базиран на онлайн платформата HLTV за Counter-Strike 2.

Основната цел е съхранение, управление и анализ на
информация за играчи, треньори, отбори, турнири,
мачове, класирания и статистики.

## 3. Използвани технологии

* Microsoft SQL Server
* SQL Server Management Studio (SSMS)
* T-SQL
* draw.io
* Microsoft Power BI
* GitHub

## 4. Съдържание на проекта

* Концептуален модел – Chen's Database Notation.
  [Линк](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&title=ChenDiagram.drawio&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1Ool182qqIRlYEuwt-E-eoiuQDXr_uSlE%26export%3Ddownload)
  ![Снимка](Screenshot%202026-11-29%20142928.png)
* Логически модел – Crow's Foot Database Notation.
  [Линк](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&title=CrowFoot.drawio&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1sxd1iBBpdWna7XOXmJ81Z2oih_sYIeTz%26export%3Ddownload)
  ![Снимка](Screenshot%202026-11-29%20142941.png) 
* Релационна база данни с примерни данни.
  *[Линк](Hltv.sql) 
  * Съхранена процедура (Stored Procedure).
  * Функция (Function).
  * Тригер (Trigger).
* Data Warehouse модел – UML Database Notation.
  [Data Warehouse](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=classic&highlight=0000ff&edit=_blank&layers=1&nav=1&title=HLTV_Data_Warehouse.drawio&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1jdXWVYsocwte7-OR-GFl5vAizvoXj-TI%26export%3Ddownload)
  ![Снимка](Screenshot%202026-11-29%20142957.png)
* Power BI доклад с аналитични визуализации.

## 5. Инструкции за инсталация и стартиране

1. Изтеглете проекта от GitHub.
2. Стартирайте SQL Server Management Studio.
3. Отворете и изпълнете предоставения SQL скрипт.
4. Отворете Power BI файла (.pbix).
5. Настройте връзката към локалната SQL Server инстанция.
6. Натиснете Refresh, за да заредите данните.

## 6. Източници

* [HLTV](https://www.hltv.org/)
* [Microsoft SQL Server](https://learn.microsoft.com/en-us/sql/)
* [Microsoft Power BI](https://learn.microsoft.com/en-us/power-bi/)

---

*Проектът е разработен с образователна цел.*
