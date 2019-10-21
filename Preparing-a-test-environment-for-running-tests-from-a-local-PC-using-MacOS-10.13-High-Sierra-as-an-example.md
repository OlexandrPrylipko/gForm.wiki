<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->
<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ MacOS 10.13 High Sierra ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->
<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->
<h2>
    <i>
        Подготовка тестового окружения для запуска тестов с локального ПК на примере ОС MacOS 10.13 High Sierra
    </i>
</h2> 
<ol>
    <li> 
        Скачайте <strong>Java</strong> с официального сайта 
        <a href="https://www.oracle.com/technetwork/java/javase/downloads/index.html">https://www.oracle.com/</a>, 
        и установите его в папку по умолчанию.
    </li>
    <li>
        Скачайте <strong>Maven</strong> с официального сайта 
        <a href="https://maven.apache.org/download.cgi">https://maven.apache.org/</a>,
    </li>
    <li>
        Извлечь Maven с архива:
        <ul>
            <li>
                В терминале перейти в папку Dowloads, выполнив команду <code>ls Downloads</code>
            </li>
        </ul>
        <ul>
            <li>
            Переместить папку apache-maven-3.6.2 в папку Applications. Для этого выполнить команду 
            <code>mv apache-maven-3.6.2 /Applications/</code>
            </li>
        </ul>
    </li>
    <li>
        Добавьте системные переменные <code>«JAVA_HOME»</code>, <code>«M2_HOME»</code> и <code>«PATH»</code>.
        <ul>
            <li>
                Для этого перейти в папку пользователя, выполнив команду <code>cd /Users/userName/</code>. 
                Вместо userName ввести имя своего пользователя.
            </li>    
        </ul>
        <ul>
            <li>
                Открыть файл <code>.bash_profile</code>, выполнив команду <code>open -e .bash_profile</code>. 
                Если такого файла нет, создать его, выполнив команду <code>touch .bash_profile</code>
            </li>    
        </ul>
        <ul>
            <li>
                Добавить в файл <code>.bash_profile</code> три значения: <br>
                <code>export JAVA_HOME=$(/usr/libexec/java_home)</code> <br>
                <code>export M2_HOME=/Applications/apache-maven-3.6.2</code> <br>
                <code>export PATH=$PATH:$M2_HOME/bin</code>
            </li>
        </ul>
    </li>
    <li>
        Сохраниете изминения, и после этого загрузите переменные следующей командой: <br>
        <code>source .bash_profile</code>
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
        Перейти в каталог, куда будет клонирован проект, например <code>/Documents/MyProjects</code>, 
        и в терминале выполнить команду <code>git clone https://gitlab.zae.cc/es/essaySharkBW-tests.git</code>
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
    По умолчанию тесты запускаются в браузере Firefox, в режиме <code>headless</code> для Linux.
</p>
<p>
    Изменить браузер, в котором нужно запустить тесты на Вашей ОС, можно в папке <code>\src\main\resources</code> 
    в файле <code>config.properties</code>. 
</p>
<p>
    Тесты на MacOS можно запускать в браузерах Chrome, Firefox и Safari. <br>
    <strong>P.S.</strong> Если тесты в браузере Safari не запускаются, возможно потребуется настройка браузера. Для
    этого нужно перейти в настройки браузера, и включить опцию 'Разрешить удаленную автоматизацию', которая находится 
    в строке меню браузера.
</p> 
<h5>
    Способ 1. С помощью консоли, выполнив команду:
</h5>  
<ol>  
    <li>
        В папке проекта <code>gForm</code> в терминале выполнить команду <br>
        <code>mvn clean test -Dtest=SendForm allure:serve -Dmaven.test.failure.ignore=true</code> <br>
    </li>  
    <li>
        После прохождения тестов в браузере автоматически будет открыт отчет.
    </li>  
</ol>  
<h5>
    Способ 2. С помощью консоли, выполнив команду ./runTests.sh:
</h5>  
<ol>  
    <li>
        В папке проекта <code>gForm</code> в консоли выполнить команду <code>./runTests.sh</code>.
    </li>  
    <li>
        После прохождения тестов в браузере автоматически будет открыт отчет.
    </li>  
</ol>  
</ol>
<p>
    Отчеты о пройденных/заваленных тестах можно посмотреть в меню <code>Behaviors</code> в Allure-отчете, 
    который автоматически запустится после прогона всех тестов.
</p>