[1]. Установка Symfony, просто Symfony

        - sudo curl -LsS https://symfony.com/installer -o /usr/local/bin/symfony
        - sudo chmod a+x /usr/local/bin/symfony
    
[3]. Создаем первый проект... но сперва проверим, создали ли мы для него подходящий климат...
    LAMP... он и в Индии LAMP.

    Создаем vhost:

	    - cd /etc/apache2/sites-available/
	    - sudo touch practice.com.conf
	    - sudo gedit practice.com.conf

        /** Игнорируем рекомендацию кидать проекты в отдельную директорию, к примеру домашнюю...  
            на данный момент у нас {меня не так уж и много проектов, чтобы их разграничивать
                пока что будут все в одном месте, но со временем рекомендация будет заюзана}**/

	        <VirtualHost *:80>
		        ServerAdmin jovany@ua.fm
		        ServerName practice.com
		        ServerAlias www.practice.com
		        DocumentRoot /var/www/practice.com/web
		        <Directory /var/www/practice.com/web>
		            AllowOverride All
		            Order Allow,Deny
		            Allow from All
		        </Directory>
		        ErrorLog ${APACHE_LOG_DIR}/error.log
		        CustomLog ${APACHE_LOG_DIR}/access.log combined
	        </VirtualHost>

	    Сохраняем и применяем.

	        - sudo a2ensite practice.com.conf

	    Прописываемся в хостсах

	        - sudo gedit /etc/hosts

	        127.0.0.1	practice.com
	        127.0.0.1	www.practice.com

[1]. Создаем проект? Ок!
    
        - cd /var/www/
        - symfony new practice.com

	        уже 3.1.7? оу, еще же на уроке была 3.1.6)

    Дальше на арену выходит Git, создаем новый репозиторий для дз#6

    - cd practice.com
    - git init
    - git remote add origin https://github.com/2jovany/hw6-symfony.git
    - git status
    - git add .
    - git commit -m "Hello Symfony"
    - ...
    - ...
    - git push -u origin master
    
    Хотя стоп... сказано было ставить через composer?!? Ок!

    - cd /var/www
    - sudo rm -rf ./practice.com/
    - composer create-project symfony/framework-standard-edition practice.com

    А это уже поинтереснее... поинформативнее, ну и подольше соответственно, есть время подумать)
    Error 500... отсыпим себе прав... но по хорошему нужно курить ACL

    - chmod 777 -R ./practice.com/

    Хм... тот же Welcome to Symfony 3.1.7... а в чем же разница?..
    Пришло время столкнуть частицы... запускаем коллайдер)

    - git ?!?

    есть ли разница? архиглобально нет... но если ставить через composer то получим дополнительно composer.lock и плюс чего-то там в composer.json... по идее тот же эффект можно получить если поставить symfony через фирменную утилиту а потом уже в проекте подключить composer.
    Долой лирику... проверим, все ли готово к созданию первого бандла. 

    - bin/symfony_requirements

         * Vendors should be installed in order to check all requirements.
           > Run the "composer install" command.

         * intl ICU version installed on your system is outdated (55.1) and
           does not match the ICU data bundled with Symfony (57.1)
           > To get the latest internationalization data upgrade the ICU
           > system package and the intl PHP extension.

    composer install... с горем пополам... надо еще научиться решать конфликты после слияния веток)
    по поводу второго ворнинга - хз, что-то в скайп-группе обсуждалось)

[2]. Совсем забыли о нашем PhpStorm...

    Парочка фото... на память)

    - плагины http://pix.toile-libre.org/upload/original/1479765020.png
    - Directories http://pix.toile-libre.org/upload/original/1479765273.png

[4]. Пришел долгожданный час рождения первого... но такого пустого бандла

    - example$/>: bin/console generate:bundle --shared --namespace=SomeCompany/ProjectBundle --format=yml
    - myBundle$/>: bin/console generate:bundle --shared --namespace=HelloSympony/HelloBundle --format=yml

    Судя по этому сообщению "Everything is OK! Now get to work :)." Symfony ко мне благосклонна)

    Осталось все это дело залить на гит и посмотреть, что и где поменялось... но для этого создадим коммит в другой ветке... дабы пулреквест имел место быть)

    - git checkout HelloBundle
    - git status

    И что мы видим:

    - изменено:      app/AppKernel.php
    - изменено:      app/config/routing.yml

    Неотслеживаемые файлы:

        src/HelloSympony/
        
    - git add .
    - git status
      
      изменено:      app/AppKernel.php
      изменено:      app/config/routing.yml
      новый файл:    src/HelloSympony/HelloBundle/Controller/DefaultController.php
      новый файл:    src/HelloSympony/HelloBundle/DependencyInjection/Configuration.php
      новый файл:    src/HelloSympony/HelloBundle/DependencyInjection/HelloSymponyHelloExtension.php
      новый файл:    src/HelloSympony/HelloBundle/HelloSymponyHelloBundle.php
      новый файл:    src/HelloSympony/HelloBundle/Resources/config/routing.yml
      новый файл:    src/HelloSympony/HelloBundle/Resources/config/services.yml
      новый файл:    src/HelloSympony/HelloBundle/Resources/views/Default/index.html.twig
      новый файл:    src/HelloSympony/HelloBundle/Tests/Controller/DefaultControllerTest.php

        {{о, так гораздо лучше, осталось заглянуть, что там создалось под капотом}}

    - git commit -m "Create First Bundle!"
    - git push -u origin HelloBundle  