Welcome to the gibdd-service wiki!

This service help client send requests from Android devices to gibdd.ru

Structure of project:

package ru.android_studio.gibdd_servis;

camera
* Для взаимодействия с камерой телефона

ocr
* для распознавания символов с картинки телефона

car 
* [[Проверка машины|https://github.com/android-group/gibdd-service/wiki/%D0%9F%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-%D0%BC%D0%B0%D1%88%D0%B8%D0%BD%D1%8B]]
* Проверка наличия неоплаченных штрафов по данным транспортного средства

driver
* [[Проверка водителя|https://github.com/android-group/gibdd-service/wiki/%D0%9F%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-%D0%B2%D0%BE%D0%B4%D0%B8%D1%82%D0%B5%D0%BB%D1%8F]]
* Проверка водительского удостоверения

fine
* [[Проверка штрафов|https://github.com/android-group/gibdd-service/wiki/%D0%9F%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-%D1%88%D1%82%D1%80%D0%B0%D1%84%D0%BE%D0%B2]]

* Проверка наличия неуплаченных штрафов по данным транспортного средства

question
* [[Прием обращений|https://github.com/android-group/gibdd-service/wiki/%D0%9F%D1%80%D0%B8%D0%B5%D0%BC-%D0%BE%D0%B1%D1%80%D0%B0%D1%89%D0%B5%D0%BD%D0%B8%D0%B9]]
* Направление обращения в госавтоинспекцию
* Обращения, направленные в электронном виде через официальный сайт Госавтоинспекции (www.gibdd.ru), поступают в выбранное подразделение Госавтоинспекции на региональном уровне или непосредственно в ГУОБДД МВД России.
Перед отправкой электронного обращения необходимо корректно заполнить анкету.


gibdd
* Общий функционал для всех запросов через официальный сайт Госавтоинспекции (www.gibdd.ru)
* Запрос капчи
** для старой версии сайта PHPSESSID
** для новой версии сайта JSESSIONID

ActivityWithMenu - если вы создаете активити в котором должно быть нижнее меню, наследуйтесь от этого класса и переопределяйте метод protected abstract int getCurrentMenuId(); с указанием текущего экрана. 
Добавляет обработку действий над нижнем меню. ВАЖНО! Использовать стандартные id для меню и к сожалению делать копипаст меню. TODO вынести в импортируемый xml

ActivityWithMenuAndOCR - к ActivityWithMenu добавляет возможность и инициализации ocr пакета

ActivityWithMenuAndOCRAndCaptcha - добавляет запрос на сервер для получения капчи от ГИБДД в onCreate Activity и по onClick обновлять капчу на экране

MainActivity - Главное меню

SplashActivity - С нее начинается работа приложения. Activity с картинкой заставки