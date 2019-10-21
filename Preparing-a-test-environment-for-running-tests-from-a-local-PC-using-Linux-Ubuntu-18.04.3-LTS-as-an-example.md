<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->
<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ Linux Ubuntu 18.04.3 LTS ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->
<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->
<h2>
    <i>
        Подготовка тестового окружения для запуска тестов с локального ПК на примере ОС Linux Ubuntu 18.04.3 LTS
    </i>
</h2> 
<ol>
    <li>
        Установите последнюю версию OpenJDK (JDK и JRE), выполнив в терминале команду: <br>
        <code>sudo apt-get install default-jdk</code>.
    </li>
    <li>
        Установите последнюю версию Maven, выполнив команду <br>
        <code>sudo apt install maven</code></li>
    <li>
        Получите права суперпользователя. Чтобы их получить, выполните команды ниже:<br>
            <code>sudo apt-get install -y nautilus-admin</code> <br>
            <code>sudo add-apt-repository ppa:noobslab/apps</code> <br>
            <code>sudo apt-get update</code> <br>
            <code>nautilus -q</code> <br>
    </li>
    <li>
        Добавьте системные переменные <code>«JAVA_HOME»</code> и <code>«M2_HOME»</code>.
        Для этого в папке <code>/etc/</code> откройте от имени администратора файл <code>environment</code> в любом 
        текстовом редакторе, и добавьте следующие строки под переменной <code>PATH</code>: <br>
        <code>JAVA_HOME="/usr/lib/jvm/java-11-openjdk-amd64"</code> <br>
        <code>M2_HOME="/usr/share/maven"</code> <br>
        <code>MAVEN_HOME="/usr/share/maven"</code>
    </li>
    <li>
        Сохраниете изминения, и после этого загрузите переменные следующей командой: <br>
        <code>source /etc/environment</code>
    </li>
    <li>
        Проверяем значение <code>JAVA_HOME</code> и <code>M2_HOME</code> командами <br>
        <code>echo $JAVA_HOME</code> и <code>echo $M2_HOME</code>. <br>
        Должен быть указан путь к папке с JDK, например: <code>/usr/lib/jvm/java-11-openjdk-amd64/</code>, и путь 
        к папке с Maven, например: <code>/usr/share/maven</code>
    </li>
    <li>
        Запустите консоль, и убедитесь, что Java и Maven установлены. Для этого выполните команды: <br> 
            <code>$ java -version</code> <br>  
            <code>$ mvn -version</code> <br> 
        Если версии Java и Maven отображаются, значит все выполнено верно.  
    </li>
</ol>
<h4>
    <i>
        Подготовка к запуску тестов на локальном ПК
    </i>
</h4>
<ol>  
     <li>
        Установите <strong>Git</strong> командой <br>
        <code>sudo apt-get install git</code>
     </li>
     <li>
        Установите <strong>Curl</strong> командой <br> 
        <code>sudo apt install curl</code>
     </li>
     <li>
        Перейти в каталог, куда будет клонирован проект, например <code>/home/username/Documents/MyProjects</code>, 
        и в консоли выполнить команду <br>
        <code>git clone https://gitlab.zae.cc/es/essaySharkBW-tests.git</code>
     </li>  
     <li>
        Перейти в папку проекта, выполнив команду <code>cd essaySharkBW-tests</code>
     </li>
     <li>
        В терминале выполнить команду <code>./build.sh</code>, выбрать свою операционную систему, и дождаться 
        окончания загрузки драйверов.
     </li>
</ol> 
<h4>
    <i>
        Запуск тестов на локальном ПК.
    </i>
</h4> 
<p>
    По умолчанию тесты запускаются в браузере Firefox, в режиме <code>headless</code>.
</p>
<p>
    Изменить браузер, в котором нужно запустить тесты, можно в папке <code>\src\main\resources</code> 
    в файле <code>config.properties</code>. 
</p>
<p>
    Если браузер Chrome не установлен, скачать и установить его можно с официального сайта 
    <a href="https://www.google.com/intl/ru/chrome/">https://www.google.com/intl/ru/chrome/</a>.
    После установки обязательно проверить, чтобы была верно указана системная переменная. Для этого выполнить 
    команду <code>which google-chrome</code>. Должен быть указан путь к папке установки, 
    например: <code>/usr/bin/google-chrome</code><br>
    Браузер Firefox можно установить, выполнив команду <code>sudo apt-get install firefox</code>
</p>
<h5>
    Способ 1. С помощью консоли, передавая в параметре названия клона, на котором нужно запустить тесты:
</h5>
<ol>  
    <li>
        В папке проекта <code>essaySharkBW-tests</code> в консоли выполнить команду 
        <code>mvn clean test -Dtest=EssayBullsCom allure:serve -Dmaven.test.failure.ignore=true</code>, 
        где в параметре <code>-Dtest</code> передаем название сайта в формате 
        <a href="https://ru.wikipedia.org/wiki/CamelCase">CamelCase</a>, то есть каждое новое слово пишем с 
        большой буквы.<br>  
        Например: <code>EssayBullsCom</code>, <code>AssignCodeCom</code>, <code>WritingCheapCom</code>
    </li>  
    <li>
        После прохождения тестов в браузере автоматически будет открыт отчет.
    </li>  
</ol>
<h5>
    Способ 2. С помощью консоли, выбирая нужный клон в списке:
</h5>  
<ol>  
    <li>
        В папке проекта <code>essaySharkBW-tests</code> в консоли выполнить команду <code>./runTests.sh</code>, 
        и выбрать клон, на котором нужно запустить тесты.
    </li>  
    <li>
        После прохождения тестов в браузере автоматически будет открыт отчет.
    </li>  
</ol>
<p>
    Отчеты о пройденных/заваленных тестах можно посмотреть в меню <code>Behaviors</code> в Allure-отчете, 
    который автоматически запустится после прогона всех тестов.
</p>