делаем виртуальное окружение

    virtualenv --system-site-packages my_pynformatics/
    cd my_pynformatics
    source bin/activate

ставим необходимые пакеты

    pip install pyramid pyramid_tm pyramid-debugtoolbar zope.sqlalchemy phpserialize jsonpickle demjson requests bs4

Ставим python-dev, libmysqlclient-dev, cyton, oursql

    sudo apt-get install python-dev

    sudo apt-get install libmysqlclient-dev

    pip install cython

    pip install https://launchpad.net/oursql/py3k/py3k-0.9.4/+download/oursql-0.9.4.zip


скачиваем реп

    git clone git@github.com:InformaticsMskRu/informatics-mccme-ru.git dev
    cd dev/


копируем /var/pynformatics3_skorja/dev/development.ini в локальную папку /dev

заводим файлик с конфигурацией пакета (копируем из какого-нибудь существующего инстанса, меняем порт) (для souce_tree берем другой ini)

    development.ini

запускаем сервер

    pserve -v development.ini

заходим через браузер  на informatics.msk.ru:порт