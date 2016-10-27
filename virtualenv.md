делаем виртуальное окружение

    virtualenv --system-site-packages my_pynformatics/
    cd my_pynformatics
    source bin/activate

ставим необходимые пакеты

    pip install pyramid pyramid_tm pyramid-debugtoolbar zope.sqlalchemy phpserialize jsonpickle demjson requests

копируем недостающие пакеты

    oursql

скачиваем реп

    git clone git@github.com:InformaticsMskRu/informatics-mccme-ru.git dev
    cd dev/