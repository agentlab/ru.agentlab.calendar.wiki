## Скачайте и установите Eclipse Installer (Oomph)
* Скачать [Eclipse Installer (Oomph)](https://wiki.eclipse.org/Eclipse_Installer)
* Установить Eclipse Installer (Oomph)
* Запустить мастер настройки

## Переключиться в режим Advanced

[[images/Oomph_SwitchAdvanced.png]]

## В окне Products настроить базовый продукт
Выбрать настройки:
* Product: Eclipse IDE for Java Developers
* Product Version: Latest Release (Mars)
* Java: Java 8

[[images/Oomph_ProductSelection.PNG]]

## В окне Projects добавить файлы конфигурации проектов
Выделить папку Github.com
При помощи кнопки с зеленым знаком «плюс» добавить URL-ссылку на файл конфигурации:
* **https://raw.githubusercontent.com/agentlab/ru.agentlab.calendar/master/setup/ru.agentlab.calendar.setup/ru.agentlab.calendar.setup**

[[images/Oomph_AddSetupConfig.png]]
 
## В окне Projects выбрать проекты системы, которые вы будете дорабатывать
После добавления нужного(ых) файла(ов) конфигурации проектов, необходимо выбрать проекты в окне Projects.
Для этого выберите родительский проект с общими настройками Calendar Root.

[[images/Oomph_ProjectSelection.PNG]]

## Настройка Eclipse IDE и проектов
После нажатия кнопки Finish на последнем окне Eclipse Installer произойдет следующее:
* Скачивание выбранного продукта Eclipse и дополнительных плагинов Eclipse из настроек проектов
* Настройка Eclipse IDE
* Клонирование репозитариев и импорт проектов из них в Eclipse IDE
* Скачивание бинарных зависимостей проектов и формирование целевой платформы

## Обновление maven-зависимостей и принудительная пересборка системы
После завершения настройки необходимо:
* выделить любой maven-проект (с буквой М)
* из контекстного меню выбрать Maven->Update Project...
* в появившемся окне нажать Select All и OK
В результате произойдет принудительная пересборка и обновление настроек всех проектов из файлов Maven

## Настроенная среда разработки Eclipse IDE
Должна выглядеть так:

[[images/Eclipse_Configured.PNG]]
