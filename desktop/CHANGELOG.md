# Dictum Nothy — changelog

## 2.1.115 — 2026-12-14

### Русский

Установщик Windows подписан компанией Wellwon Limited. Если у вас версия 2.1.114 или более ранняя, выйдите из Dictum и один раз установите обновление вручную с сайта Dictum. На Mac обновление работает как обычно.

- Перед установкой следующего обновления Dictum для Windows проверит подпись установщика и сверит сертификат издателя.
- Обновлены компоненты интерфейса и управления окнами на macOS и Windows. Расшифровка файлов и ссылок и запись экрана пока доступны только на Mac.

### English

The Windows installer is signed by Wellwon Limited. If you have version 2.1.114 or earlier, quit Dictum and install this update manually from the Dictum website once. Mac updates work as usual.

- Before installing the next update, Dictum for Windows will verify the installer signature and check the publisher certificate.
- Updated the interface and window management components on macOS and Windows. File and link transcription and screen recording remain available only on Mac.

### Español

Wellwon Limited firma el instalador de Windows. Si usa la versión 2.1.114 o una anterior, salga de Dictum e instale esta actualización manualmente desde el sitio de Dictum una vez. En Mac, las actualizaciones funcionan como siempre.

- Antes de instalar la próxima actualización, Dictum para Windows verificará la firma del instalador y el certificado del editor.
- Actualizamos los componentes de la interfaz y la gestión de ventanas en macOS y Windows. La transcripción de archivos y enlaces y la grabación de pantalla siguen disponibles solo en Mac.

## 2.1.114 — 2026-12-14

### Русский

Русская диктовка теперь распознаётся моделью GigaAM v4 — точнее и так же быстро. Обновления скачиваются надёжно и с места обрыва, а само обновление стало вдвое меньше. Снова выходит версия для Windows.

- Диктовка на русском теперь распознаётся моделью GigaAM v4, на английском и испанском — как раньше, Parakeet. Выбор — в настройках, «Движок диктовки»: «Авто (по языку)» выбирает GigaAM для русского интерфейса и Parakeet для остальных; можно закрепить любую из моделей. Пока GigaAM не скачана (около 250 МБ), диктовка работает через Parakeet, а модель докачивается в фоне.
- Обновления скачиваются надёжно: при обрыве связи загрузка продолжается с того же места, в том числе после перезапуска Dictum, а после сбоя Dictum сам повторяет попытку. В меню Dictum виден ход загрузки, щелчок по нему возобновляет её. Карточка обновления больше не зависает на проверке и при ошибке показывает кнопку «Повторить».
- Обновление стало вдвое меньше: компонент для расшифровки видеоссылок (около 55 МБ) больше не входит в каждое обновление и скачивается при первой ссылке или по кнопке в настройках расшифровки. Загрузку можно отменить и продолжить.
- Для русской речи в расшифровке файлов и ссылок используется GigaAM v4 вместо v3. Прежняя модель v3 (около 227 МБ) удаляется при запуске.
- Исправление одной буквы (например, «и» на «b») больше не вызывает предложение добавить его в исключения: такие пары без соседнего слова только мешали.
- Щелчки и прокрутка на Mac больше не ждут Dictum: приложение только наблюдает за ними и не может задержать их, даже когда занято.
- Windows: новая версия с диктовкой на GigaAM v4 для русского и Parakeet для английского и испанского. Установщик пока без цифровой подписи: скачайте его со страницы загрузки и запустите вручную; если Windows предупредит о неизвестном издателе, нажмите «Подробнее» → «Выполнить в любом случае». Обновление из приложения на Windows заработает после подписи. Расшифровка файлов и запись экрана пока есть только на Mac.

### English

Russian dictation now uses the GigaAM v4 model: more accurate and just as fast. Updates download reliably and resume where they stopped, and the update itself is half the size. A new Windows version is out again.

- Russian dictation now uses the GigaAM v4 model; English and Spanish stay on Parakeet. Choose in Settings, «Dictation engine»: «Auto (by language)» picks GigaAM for a Russian interface and Parakeet otherwise, or pin either model. Until GigaAM is downloaded (about 250 MB), dictation uses Parakeet and the model downloads in the background.
- Updates download reliably: if the connection drops, the download continues from where it stopped, even after Dictum restarts, and Dictum retries by itself after a failure. The Dictum menu shows the download progress, and clicking it resumes the download. The update card no longer gets stuck on verifying and shows a Retry button after an error.
- Updates are half the size: the component for transcribing video links (about 55 MB) is no longer part of every update; it downloads with your first link or from a button in the transcription settings. You can cancel and resume it.
- Transcribing files and links now uses GigaAM v4 instead of v3 for Russian speech. The old v3 model (about 227 MB) is removed at launch.
- Correcting a single letter no longer offers to add it to the exceptions: such pairs without a neighbouring word only got in the way.
- Clicks and scrolling on the Mac no longer wait for Dictum: it only observes them and cannot delay them, even when busy.
- Windows: a new version with GigaAM v4 dictation for Russian and Parakeet for English and Spanish. The installer is not digitally signed yet: download it from the download page and run it manually; if Windows warns about an unknown publisher, choose «More info» → «Run anyway». In-app updates on Windows will work once the installer is signed. File transcription and screen recording are Mac-only for now.

### Español

El dictado en ruso ahora usa el modelo GigaAM v4: más preciso e igual de rápido. Las actualizaciones se descargan de forma fiable y continúan donde se cortaron, y la actualización ocupa la mitad. Vuelve a haber versión para Windows.

- El dictado en ruso ahora usa el modelo GigaAM v4; el inglés y el español siguen con Parakeet. Elija en Ajustes, «Motor de dictado»: «Automático (por idioma)» usa GigaAM si la interfaz está en ruso y Parakeet en los demás casos, o fije cualquiera de los dos. Hasta que GigaAM se descargue (unos 250 MB), el dictado usa Parakeet y el modelo se descarga en segundo plano.
- Las actualizaciones se descargan de forma fiable: si se corta la conexión, la descarga continúa desde donde se quedó, incluso tras reiniciar Dictum, y Dictum reintenta solo tras un fallo. El menú de Dictum muestra el progreso, y al pulsarlo se reanuda la descarga. La tarjeta de actualización ya no se queda en la verificación y tras un error muestra el botón Reintentar.
- Las actualizaciones ocupan la mitad: el componente para transcribir enlaces de vídeo (unos 55 MB) ya no va en cada actualización; se descarga con el primer enlace o desde un botón en los ajustes de transcripción. Puede cancelar y reanudar la descarga.
- La transcripción de archivos y enlaces ahora usa GigaAM v4 en lugar de v3 para el habla rusa. El modelo v3 anterior (unos 227 MB) se elimina al iniciar.
- Corregir una sola letra ya no ofrece añadirla a las excepciones: esos pares sin una palabra vecina solo estorbaban.
- Los clics y el desplazamiento en el Mac ya no esperan a Dictum: solo los observa y no puede retrasarlos, ni siquiera cuando está ocupado.
- Windows: una nueva versión con dictado GigaAM v4 para ruso y Parakeet para inglés y español. El instalador aún no tiene firma digital: descárguelo desde la página de descargas y ejecútelo manualmente; si Windows avisa de un editor desconocido, elija «Más información» → «Ejecutar de todas formas». Las actualizaciones desde la app en Windows funcionarán cuando el instalador esté firmado. La transcripción de archivos y la grabación de pantalla siguen siendo solo para Mac.

## 2.1.112 — 2026-12-07

### Русский

Расшифровка файлов, ссылок и записей экрана прямо в Dictum, запись экрана со звуком. Исправлено невидимое окно обновления, которое перекрывало строку меню и не давало нажать «Обновить».

- Окно обновления было невидимым, но при этом перехватывало щелчки над строкой меню вокруг выреза экрана, включая значок Dictum: казалось, что кнопка «Обновить» не нажимается, а строка меню «умерла» до перезапуска Dictum. Теперь окно видно, оно принимает щелчки только когда нарисовано и никогда не перекрывает строку меню. «Проверить обновления» в меню Dictum сначала проверяет и, если обновлений нет, просто сообщает об этом уведомлением.
- Расшифровка: перетащите на панель Dictum аудио или видео, вставьте ссылку на видео или выберите «Расшифровать в Dictum» в Finder. Dictum расшифрует запись на вашем Mac, разделит её по говорящим и сохранит текст и субтитры в папку «Фильмы/Dictum». Ход работы виден на карточке в правом верхнем углу.
- Запись экрана: выберите область, при желании включите микрофон и звук системы. Окна Dictum в запись не попадают, а готовое видео можно сразу расшифровать.
- Запросы доступа к микрофону и записи экрана, а также пункт в Finder теперь на языке вашей системы: русском, английском или испанском.

### English

Transcribe files, links and screen recordings right in Dictum, and record your screen with sound. Fixed the invisible update window that covered the menu bar and kept the Update button out of reach.

- The update window was invisible yet caught clicks over the menu bar around the notch, including the Dictum icon: the Update button seemed dead and the menu bar stopped responding until Dictum was restarted. Now the window is visible, takes clicks only once it is drawn and never covers the menu bar. «Check for updates» in the Dictum menu checks first and, when you are up to date, just tells you so with a notification.
- Transcription: drop audio or video on the Dictum panel, paste a video link or choose «Transcribe in Dictum» in Finder. Dictum transcribes it on your Mac, splits it by speaker and saves the text and subtitles to Movies/Dictum. Progress shows on a card in the top right corner.
- Screen recording: pick an area and, if you like, turn on the microphone and system sound. Dictum's own windows stay out of the recording, and the finished video can be transcribed right away.
- The microphone and screen recording permission prompts and the Finder item now follow your system language: Russian, English or Spanish.

### Español

Transcriba archivos, enlaces y grabaciones de pantalla directamente en Dictum, y grabe la pantalla con sonido. Corregida la ventana de actualización invisible que tapaba la barra de menús e impedía pulsar Actualizar.

- La ventana de actualización era invisible pero capturaba los clics sobre la barra de menús alrededor de la muesca, incluido el icono de Dictum: el botón Actualizar parecía no responder y la barra de menús dejaba de funcionar hasta reiniciar Dictum. Ahora la ventana se ve, solo acepta clics cuando está dibujada y nunca tapa la barra de menús. «Buscar actualizaciones» en el menú de Dictum primero comprueba y, si ya tiene la última versión, solo se lo indica con una notificación.
- Transcripción: arrastre audio o vídeo al panel de Dictum, pegue un enlace de vídeo o elija «Transcribir en Dictum» en Finder. Dictum lo transcribe en su Mac, lo separa por hablantes y guarda el texto y los subtítulos en Películas/Dictum. El progreso se ve en una tarjeta en la esquina superior derecha.
- Grabación de pantalla: elija un área y, si quiere, active el micrófono y el sonido del sistema. Las ventanas de Dictum no aparecen en la grabación y el vídeo terminado se puede transcribir al momento.
- Las solicitudes de acceso al micrófono y a la grabación de pantalla, y la opción de Finder, ahora siguen el idioma del sistema: ruso, inglés o español.

## 2.1.111 — 2026-12-02

### Русский

Если у вас кнопка обновления серая дольше 15 минут, закройте окно (Esc) и скачайте Dictum с dictumpro.app. Невидимая панель больше не перехватывает набор при запуске Dictum, а автообновление не оставит вас на старой версии без окна обновления.

- В старых версиях (2.1.107 и раньше) окно обновления открывается до того, как новая версия скачалась, и кнопка остаётся серой, пока идёт загрузка. Если она серая дольше 15 минут, скорее всего загрузка с GitHub у вас не проходит: нажмите Esc, выйдите из Dictum через значок в строке меню и скачайте новую версию с dictumpro.app, затем перетащите её в «Программы» с заменой. С 2.1.109 Dictum обновляется сам.
- При запуске Dictum, в том числе при входе в систему, macOS на долю секунды отдавала клавиатуру ещё невидимой панели, и набор в вашем приложении мог прерваться. Теперь панель получает клавиатуру, только когда её видно.
- Если новая версия скачалась, но за сутки так и не установилась сама, Dictum снова показывает окно обновления. Если скачать её не удалось, окно обновления появляется с рабочей кнопкой «Скачать», а не пропадает совсем.
- Пока скачанное обновление ждёт удобного момента, Dictum не проверяет его каждые 5 секунд, а спит до следующего решения: меньше лишней работы в фоне.

### English

If your update button stays grey for more than 15 minutes, close the window (Esc) and download Dictum from dictumpro.app. The invisible panel no longer takes your typing when Dictum starts, and automatic updates can no longer leave you on an old version without the update window.

- In older versions (2.1.107 and earlier) the update window opens before the new version has downloaded, and the button stays grey while the download runs. If it stays grey for more than 15 minutes, the download from GitHub most likely does not get through: press Esc, quit Dictum from its menu bar icon, download the new version from dictumpro.app and drag it into Applications, replacing the old one. From 2.1.109 on Dictum updates itself.
- When Dictum started, including at login, macOS briefly gave the keyboard to the still invisible panel, and typing in your app could be interrupted. Now the panel takes the keyboard only when you can see it.
- If a new version downloaded but did not install itself within a day, Dictum shows the update window again. If it could not be downloaded, the update window appears with a working Download button instead of not appearing at all.
- While a downloaded update waits for a good moment, Dictum no longer checks it every 5 seconds but rests until its next decision: less background work.

### Español

Si el botón de actualizar sigue gris más de 15 minutos, cierre la ventana (Esc) y descargue Dictum en dictumpro.app. El panel invisible ya no captura lo que escribe al iniciar Dictum, y las actualizaciones automáticas ya no pueden dejarle en una versión antigua sin la ventana de actualización.

- En versiones antiguas (2.1.107 y anteriores) la ventana de actualización se abre antes de que se descargue la nueva versión, y el botón sigue gris mientras dura la descarga. Si sigue gris más de 15 minutos, lo más probable es que la descarga desde GitHub no llegue: pulse Esc, salga de Dictum desde su icono en la barra de menús, descargue la nueva versión en dictumpro.app y arrástrela a Aplicaciones reemplazando la anterior. Desde 2.1.109 Dictum se actualiza solo.
- Al iniciar Dictum, también al iniciar sesión, macOS daba el teclado durante un instante al panel aún invisible y lo que escribía en su app podía interrumpirse. Ahora el panel solo toma el teclado cuando se ve.
- Si una versión nueva se descargó pero no se instaló sola en un día, Dictum vuelve a mostrar la ventana de actualización. Si no se pudo descargar, la ventana aparece con un botón Descargar que funciona, en lugar de no aparecer.
- Mientras una actualización descargada espera un buen momento, Dictum ya no la revisa cada 5 segundos, sino que descansa hasta su siguiente decisión: menos trabajo en segundo plano.

## 2.1.109 — 2026-12-02

### Русский

Установите это обновление: если кнопка «Установить сейчас» серая, подождите, пока пакет загрузится. Дальше Dictum будет обновляться сам. Исправлены невидимое окно, которое перехватывало клики, и запись без панели.

- Кнопка «Установить сейчас» была серой и не нажималась, потому что окно обновления открывалось раньше, чем пакет успевал загрузиться. Теперь окно появляется, только когда обновление готово к установке. Если у вас кнопка серая сейчас, подождите минуту-две, пока не появится «Пакет загружен», или скачайте Dictum с dictumpro.app.
- Dictum обновляется сам. Новая версия скачивается в фоне и ставится, когда вы им не пользуетесь: запись не идёт, панель закрыта или её текст сохранён в Историю. Перед перезапуском вверху экрана на секунду появляется «Dictum обновляется». Если установка трижды не удалась, Dictum покажет окно обновления, как раньше.
- Окна Dictum больше не перехватывают клики и клавиатуру, пока их не видно: ни до того, как окно нарисовалось, ни в прозрачных полях по краям. Если содержимое окна сломалось (так macOS иногда поступает при нехватке памяти), Dictum восстанавливает его сам, без перезапуска; раньше оставалась невидимая область под вырезом экрана, а запись шла без панели до перезапуска приложения. Если в этот момент шла запись, вверху экрана появится «Панель не открылась».
- Dictum отправляет нам обезличенные отчёты о сбоях: только вид сбоя, версию и числа, без вашего текста, путей к файлам и названий окон. Так мы узнаём о проблемах раньше, чем вы о них напишете.

### English

Install this update: if the Install now button is grey, wait until the package finishes downloading. From now on Dictum updates itself. Fixed an invisible window that caught clicks and recording without a panel.

- The Install now button was grey and could not be pressed because the update window opened before the package finished downloading. Now the window appears only when the update is ready to install. If your button is grey right now, wait a minute or two until «Package downloaded» appears, or download Dictum from dictumpro.app.
- Dictum updates itself. A new version downloads in the background and installs when you are not using Dictum: no recording is running, the panel is closed or its text is saved to History. Before the restart «Dictum is updating» appears at the top of the screen for a second. If the install fails three times, Dictum shows the update window as before.
- Dictum windows no longer take clicks or the keyboard while you cannot see them: not before the window has drawn, and not in the transparent margins at its edges. If a window's content breaks (macOS sometimes does this under memory pressure), Dictum restores it by itself without a restart; before, an invisible area stayed under the notch and recordings ran without a panel until the app was restarted. If a recording was running at that moment, «The panel did not open» appears at the top of the screen.
- Dictum sends us anonymous failure reports: only the kind of failure, the version and numbers, never your text, file paths or window titles. This way we learn about problems before you have to tell us.

### Español

Instale esta actualización: si el botón Instalar ahora está gris, espere a que termine la descarga del paquete. A partir de ahora Dictum se actualiza solo. Corregidos una ventana invisible que capturaba los clics y la grabación sin panel.

- El botón Instalar ahora estaba gris y no se podía pulsar porque la ventana de actualización se abría antes de que terminara la descarga del paquete. Ahora la ventana aparece solo cuando la actualización está lista para instalarse. Si su botón está gris ahora, espere uno o dos minutos hasta que aparezca «Paquete descargado», o descargue Dictum en dictumpro.app.
- Dictum se actualiza solo. La nueva versión se descarga en segundo plano y se instala cuando no está usando Dictum: no hay grabación, el panel está cerrado o su texto está guardado en el Historial. Antes de reiniciar aparece «Dictum se está actualizando» en la parte superior de la pantalla durante un segundo. Si la instalación falla tres veces, Dictum muestra la ventana de actualización como antes.
- Las ventanas de Dictum ya no capturan los clics ni el teclado mientras no se ven: ni antes de que la ventana se dibuje ni en los márgenes transparentes de sus bordes. Si el contenido de una ventana se rompe (macOS a veces lo hace con poca memoria), Dictum lo restaura solo, sin reiniciar; antes quedaba una zona invisible bajo la muesca y la grabación seguía sin panel hasta reiniciar la app. Si en ese momento se estaba grabando, aparece «El panel no se abrió» en la parte superior de la pantalla.
- Dictum nos envía informes de fallos anónimos: solo el tipo de fallo, la versión y números, nunca su texto, rutas de archivos ni títulos de ventanas. Así conocemos los problemas antes de que tenga que contárnoslos.

## 2.1.107 — 2026-11-27

### Русский

Исправлено: запись больше не идёт без видимого окна. Если окно не успело отрисоваться, Dictum показывает его снова, пока идёт запись; окно, оставленное открытым на другом мониторе или в полноэкранном приложении, переезжает туда, где вы работаете.

- Если при удержании клавиши записи окно не успевало отрисоваться (после сна, при нехватке памяти, после долгого простоя), Dictum прятал его, а запись продолжалась вслепую; открыть окно получалось только следующим нажатием. Теперь окно показывается снова, пока идёт запись, и ещё несколько раз после отпускания клавиши, чтобы вы увидели результат; если окно так и не открылось, вверху экрана появляется «Панель не открылась». Пока окно не видно, оно не перехватывает клавиатуру.
- Окно с текстом, оставленное открытым на другом мониторе или в другом полноэкранном приложении, при новом удержании клавиши переезжает на экран, где вы работаете, вместе с текстом. Раньше запись шла в окно, которого не было видно. Окно, в котором вы сейчас печатаете, не двигается.
- Если у вас стоит 2.1.98 или старше и запись иногда идёт без окна, а открывается оно только вторым нажатием, — это ошибка старой версии при ожидающем обновлении: установите обновление, когда запись не идёт.

### English

Fixed: recording no longer runs without a visible panel. If the panel did not paint in time, Dictum shows it again while the recording runs; a panel left open on another display or in a full-screen app moves to where you work.

- If the panel did not paint in time during a hold-to-record (after sleep, under memory pressure, after a long idle), Dictum hid it while the recording went on blind, and only the next press opened it. Now the panel is shown again while the recording runs, and a few more times after you release the key so you see the result; if it still does not open, «The panel did not open» appears at the top of the screen. While the panel is not visible it does not take the keyboard.
- A panel with text left open on another display or another full-screen app now moves, with its text, to the screen where you work when you hold the key again. Before, the recording went into a panel you could not see. A panel you are typing in does not move.
- If you are on 2.1.98 or older and the recording sometimes runs without a panel that only opens on the second press, that is a defect of the old version while an update is waiting: install the update when no recording is running.

### Español

Corregido: la grabación ya no sigue sin un panel visible. Si el panel no se dibujó a tiempo, Dictum lo vuelve a mostrar mientras se graba; un panel abierto en otra pantalla o en una app a pantalla completa se mueve a donde usted trabaja.

- Si el panel no se dibujaba a tiempo al mantener la tecla de grabación (tras el reposo, con poca memoria, tras mucho tiempo inactivo), Dictum lo ocultaba y la grabación seguía a ciegas; solo la siguiente pulsación lo abría. Ahora el panel se vuelve a mostrar mientras se graba, y unas veces más tras soltar la tecla para que vea el resultado; si aun así no se abre, aparece «El panel no se abrió» en la parte superior de la pantalla. Mientras el panel no se ve, no toma el teclado.
- Un panel con texto abierto en otra pantalla o en otra app a pantalla completa ahora se mueve, con su texto, a la pantalla donde usted trabaja al volver a mantener la tecla. Antes la grabación iba a un panel que no se veía. El panel en el que está escribiendo no se mueve.
- Si tiene 2.1.98 o anterior y a veces la grabación sigue sin panel y este solo se abre con la segunda pulsación, es un fallo de la versión antigua mientras hay una actualización pendiente: instale la actualización cuando no esté grabando.

## 2.1.99 — 2026-11-20

### Русский

Исправлено: когда в канале лежала более новая версия, окно записи открывалось через раз, а вместо него выскакивала карточка обновления. Теперь карточка показывается не чаще одного раза за запуск, никогда не мешает удержанию клавиши для записи, а быстрое повторное нажатие не отменяет открывающееся окно.

- Если у вас стояла 2.1.97, а в канале уже была 2.1.98, первое нажатие правого Cmd показывало карточку обновления, второе её закрывало и открывало окно записи, третье окно скрывало, четвёртое снова показывало карточку. Закрытие карточки нажатием не запоминалось, и она возвращалась при каждом втором открытии; при удержании клавиши карточка могла появиться без записи или запись шла без видимого окна. Теперь любая отмена карточки (второе нажатие, Escape, «Позже», удержание клавиши, таймаут отрисовки) откладывает предложение этой версии до следующего запуска, удержание всегда ведёт к записи, а решение «показать карточку или окно» принимается один раз за нажатие.
- Быстрое второе нажатие, пока окно ещё только появляется, больше не считается «закрыть»: окно остаётся. Проверка готовности речевой модели перед записью относится только к локальному движку; при выбранном Apple Speech загрузка модели Parakeet запись не блокирует.

### English

Fixed: with a newer version waiting in the channel, the recording panel opened only every other time and the update card popped up instead. The card is now offered at most once per launch, never interrupts a hold-to-record, and a quick second press no longer cancels a panel that is still appearing.

- If you were on 2.1.97 while 2.1.98 was already in the channel, the first Right Cmd press showed the update card, the second closed it and opened the recording panel, the third hid the panel and the fourth showed the card again. Closing the card with a press was not remembered, so it came back on every other open; during a hold the card could appear without recording or the recording ran without a visible panel. Now any dismissal of the card (second press, Escape, Later, a hold, the paint timeout) postpones that version's offer until the next launch, a hold always records, and the card-or-panel decision is made once per press.
- A quick second press while the panel is still appearing is no longer treated as close: the panel stays. The speech-model readiness check before recording applies only to the local engine; with Apple Speech selected, a Parakeet download does not block recording.

### Español

Corregido: con una versión más nueva esperando en el canal, el panel de grabación se abría solo una de cada dos veces y en su lugar aparecía la tarjeta de actualización. Ahora la tarjeta se ofrece como máximo una vez por inicio, nunca interrumpe la grabación con la tecla mantenida y una segunda pulsación rápida ya no cancela un panel que todavía está apareciendo.

- Si tenía 2.1.97 mientras 2.1.98 ya estaba en el canal, la primera pulsación de Cmd derecho mostraba la tarjeta de actualización, la segunda la cerraba y abría el panel de grabación, la tercera ocultaba el panel y la cuarta mostraba la tarjeta otra vez. Cerrar la tarjeta con una pulsación no se recordaba, así que volvía en cada segunda apertura; al mantener la tecla, la tarjeta podía aparecer sin grabar o la grabación seguía sin panel visible. Ahora cualquier cierre de la tarjeta (segunda pulsación, Escape, Más tarde, tecla mantenida, tiempo de dibujo agotado) aplaza la oferta de esa versión hasta el próximo inicio, mantener la tecla siempre graba y la decisión tarjeta-o-panel se toma una vez por pulsación.
- Una segunda pulsación rápida mientras el panel todavía aparece ya no se interpreta como cerrar: el panel se mantiene. La comprobación de la disponibilidad del modelo de voz antes de grabar se aplica solo al motor local; con Apple Speech seleccionado, la descarga del modelo Parakeet no bloquea la grabación.

## 2.1.98 — 2026-11-19

### Русский

Когда другое приложение включает «безопасный ввод» (поле пароля в браузере, Secure Keyboard Entry в Терминале) и свитчер раскладки из-за этого молчит, «бровь» теперь говорит об этом и, если держатель определён уверенно, предлагает перейти в него.

- Пока macOS держит «безопасный ввод», исправление раскладки не получает нажатия клавиш и молча прекращается, хотя диктовка работает; это выглядело как поломка Dictum. Теперь через полторы секунды такого режима «бровь» показывает одной строкой «Безопасный ввод: Arc — «Вход в …»» с кнопкой «Перейти», которая активирует это приложение и поднимает его окно, чтобы вы вышли из поля пароля. Если macOS не даёт уверенно назвать держателя, строка общая: «Безопасный ввод включён другим приложением». Уведомление исчезает само, когда режим снят; текст заголовков окон в диагностику не пишется.

### English

When another app turns on Secure Keyboard Entry (a password field in a browser, Terminal's Secure Keyboard Entry) and the layout switcher goes silent because of it, the brow now says so and, when the holder is identified with confidence, offers to jump to it.

- While macOS holds Secure Keyboard Entry, layout correction receives no keystrokes and silently stops although dictation keeps working; it looked like a Dictum failure. After a second and a half of that mode the brow now shows one line, "Secure input: Arc — “Sign in …”", with a Go button that activates that app and raises its window so you can leave the password field. When macOS cannot name the holder with confidence the line is generic: "Another app has secure input on". The notice disappears by itself once the mode is released; window titles are never written to diagnostics.

### Español

Cuando otra aplicación activa la entrada segura (un campo de contraseña en el navegador, Secure Keyboard Entry en Terminal) y por ello el conmutador de distribución deja de actuar, la ceja ahora lo indica y, si el responsable se identifica con certeza, ofrece ir a él.

- Mientras macOS mantiene la entrada segura, la corrección de distribución no recibe pulsaciones y se detiene en silencio aunque el dictado siga funcionando; parecía un fallo de Dictum. Tras segundo y medio en ese modo, la ceja muestra una línea, «Entrada segura: Arc — “Iniciar sesión …”», con un botón «Ir» que activa esa aplicación y trae su ventana al frente para salir del campo de contraseña. Si macOS no permite identificar al responsable con certeza, la línea es genérica: «Otra aplicación tiene activada la entrada segura». El aviso desaparece solo cuando se libera el modo; los títulos de ventana nunca se escriben en el diagnóstico.

## 2.1.97 — 2026-11-06

### Русский

Онбординг больше не ждёт загрузку речевой модели: мастер доходит до конца, а маленькая «бровь» показывает ход загрузки, готовность и ошибку с кнопкой «Повторить»; загрузку ведёт само приложение в фоне.

- Пока модель распознавания не скачалась, мастер настройки не пускал дальше шага «Модель», а «Начать работу» возвращал на первый шаг: пользователь ходил по кругу в большом окне и не мог ничего сделать. Теперь мастер завершается при любом состоянии модели, кроме явной ошибки без повтора, и сворачивается в маленькую «бровь».
- После онбординга «бровь» показывает статус модели одной строкой: «Загрузка модели… 43%», «Модель загружается…», «Модель готова» (исчезает через 3 секунды), «Не удалось загрузить модель — Повторить». Попытка диктовки до готовности не открывает панель и не пишет звук, а показывает этот статус; в открытой панели появляется подсказка с процентом.
- Загрузку модели ведёт само приложение, а не страница мастера: она начинается при запуске, если модели нет, продолжается после закрытия мастера и не запускается дважды; Настройки показывают тот же ход загрузки.

### English

Onboarding no longer waits for the speech model: the wizard reaches the end while the small brow shows the download progress, readiness and an error with Retry; the app itself drives the download in the background.

- While the recognition model was still downloading, the setup wizard blocked on the Model step and Finish sent you back to step one: you went in circles in the large window and could do nothing. The wizard now finishes in any model state except an explicit error without Retry, and collapses into the small brow.
- After onboarding the brow shows the model status on one line: "Downloading model… 43%", "Loading model…", "Model ready" (gone after 3 seconds), "Model download failed — Retry". A dictation attempt before readiness opens no panel and records nothing; it shows this status, and an open panel gets a hint with the percent.
- The app itself drives the model download, not the wizard page: it starts at launch when the model is missing, continues after the wizard closes and never runs twice; Settings shows the same progress.

### Español

La configuración inicial ya no espera a que se descargue el modelo de voz: el asistente llega al final y la pequeña ceja muestra el progreso de descarga, la disponibilidad y un error con «Reintentar»; la propia aplicación gestiona la descarga en segundo plano.

- Mientras el modelo de reconocimiento se descargaba, el asistente se bloqueaba en el paso «Modelo» y «Finalizar» devolvía al primer paso: se daba vueltas en la ventana grande sin poder hacer nada. Ahora el asistente termina en cualquier estado del modelo salvo un error explícito sin reintento y se repliega en la pequeña ceja.
- Tras la configuración, la ceja muestra el estado del modelo en una línea: «Descargando modelo… 43%», «Cargando modelo…», «Modelo listo» (desaparece a los 3 segundos), «No se pudo descargar el modelo — Reintentar». Un intento de dictado antes de estar listo no abre el panel ni graba nada; muestra este estado y, si el panel está abierto, una pista con el porcentaje.
- La propia aplicación gestiona la descarga del modelo, no la página del asistente: empieza al iniciar si falta el modelo, continúa tras cerrar el asistente y nunca se ejecuta dos veces; Ajustes muestra el mismo progreso.

## 2.1.96 — 2026-10-30

### Русский

Невидимое окно больше не перехватывает клики, а Dictum всегда открывается по хоткею: окно обновления появляется только после отрисовки и не перекрывает панель, панель и «бровь» сбрасывают приём кликов при каждом показе и скрытии, зависшие показы и уведомления снимаются по сроку.

- При ожидающем обновлении «Открыть Dictum» и хоткей открывали окно обновления до того, как оно отрисуется: прозрачное окно 800×620 под вырезом съедало клики, а каждый вызов панели глушился, пока оно «видимо». Теперь окно обновления создаётся скрытым, показывается после отрисовки точно по размеру карточки и на экране с курсором; если страница не отрисовалась за 3 секунды, окно удаляется; повторное нажатие хоткея всегда возвращает панель.
- Панель ввода и «бровь» сбрасывают приём кликов при каждом показе, скрытии, смене рабочего стола и захвате экрана; окно с нулевой прозрачностью клики не принимает. Подготовленный показ, который страница не подтвердила, снимается через 2 секунды (8 секунд для первого показа после запуска), закрытие страницы привязано к эпохе показа, а подтверждённая отрисовка считается показом даже при потере события.
- Хоткеи больше не остаются выключенными, если панель закрылась во время записи сочетания в настройках; опрос переднего приложения ушёл с главного потока, чтобы его задержка не замораживала обработку кликов; раскрытое уведомление «брови» истекает по сроку даже при зависшей странице; после захвата экрана панель возвращается на свой экран по его идентификатору; скриншот считается готовым только после открытия редактора, иначе через 5 секунд выводится сообщение и снимок остаётся на полке.

### English

An invisible window can no longer take clicks and Dictum always opens on its hotkey: the update window appears only once drawn and never blocks the panel, the panel and the brow reset click handling at every show and hide, and stuck shows and notices expire on a deadline.

- With a pending update, Open Dictum and the hotkey opened the update window before it was drawn: a transparent 800×620 window under the notch ate clicks and every panel call was swallowed while it was "visible". The update window is now created hidden, shown after it is drawn, fitted to its card and placed on the display with the cursor; if the page does not draw within 3 seconds the window is removed; a second hotkey press always brings the panel back.
- The input panel and the brow reset click handling at every show, hide, Space change and screen capture; a fully transparent window takes no clicks. A prepared show the page never confirms is abandoned after 2 seconds (8 seconds for the first show after launch), page closes are tied to the show epoch, and a confirmed paint counts as shown even if the event is lost.
- Hotkeys no longer stay disabled when the panel closed during shortcut recording in Settings; the foreground-app poll left the main thread so its delay cannot freeze click handling; an expanded brow notice expires on a deadline even with a stuck page; after a screen capture the panel returns to its own display by id; a screenshot counts as done only after the editor opens, otherwise a notice appears after 5 seconds and the shot stays on the shelf.

### Español

Una ventana invisible ya no captura clics y Dictum siempre se abre con su atajo: la ventana de actualización aparece solo una vez dibujada y nunca bloquea el panel, el panel y la ceja restablecen la gestión de clics en cada apertura y cierre, y las aperturas y avisos atascados caducan por tiempo.

- Con una actualización pendiente, Abrir Dictum y el atajo abrían la ventana de actualización antes de dibujarse: una ventana transparente de 800×620 bajo la muesca capturaba clics y cada llamada al panel se perdía mientras estaba «visible». Ahora la ventana se crea oculta, se muestra tras dibujarse, ajustada a su tarjeta y en la pantalla del cursor; si la página no se dibuja en 3 segundos, la ventana se elimina; una segunda pulsación del atajo siempre devuelve el panel.
- El panel de entrada y la ceja restablecen la gestión de clics en cada apertura, cierre, cambio de escritorio y captura de pantalla; una ventana totalmente transparente no recibe clics. Una apertura preparada que la página no confirma se abandona a los 2 segundos (8 en la primera apertura tras el inicio), los cierres de la página van ligados a la época de apertura y un dibujado confirmado cuenta como mostrado aunque se pierda el evento.
- Los atajos ya no quedan desactivados si el panel se cerró durante la grabación de una combinación en Ajustes; la consulta de la aplicación en primer plano salió del hilo principal para que su retraso no congele los clics; un aviso desplegado de la ceja caduca aunque la página esté bloqueada; tras una captura el panel vuelve a su pantalla por identificador; una captura cuenta como hecha solo cuando se abre el editor; si no, a los 5 segundos aparece un aviso y la imagen queda en la bandeja.

## 2.1.95 — 2026-10-30

### Русский

Надёжное обновление: установка находит настоящую папку приложения даже при запуске из образа диска или временной копии, ждёт реального выхода, никогда не оставляет без работающего Dictum и не зависает в окне обновления; все шаги пишутся в диагностику.

- Если Dictum был открыт прямо из образа диска или скопирован без Finder, macOS запускает его из временной копии; раньше установка обновления завершала приложение, не могла заменить его и ничего не перезапускала. Теперь установщик находит настоящую папку приложения, а при запуске с образа диска или из папки без прав на запись заранее показывает, что нужно перетащить Dictum Nothy в «Программы».
- Замена приложения ждёт реального выхода старой версии, а не одну секунду; если приложение не завершилось само, оно завершается принудительно через 5–10 секунд. При любом сбое замены прежняя версия возвращается на место и перезапускается, новая открывается только пока резервная копия ещё цела.
- Окно обновления больше не блокируется навсегда на «Устанавливаем»: каждая проверка (подпись, версия, распаковка) ограничена по времени, ошибки установки всегда показываются с кнопкой «Повторить», а если приложение не перезапустилось, через 70 секунд окно сообщает об этом и даёт закрыть себя.
- Диагностика обновлений: проверка, загрузка, распаковка, проверка подписи, установка и выход записываются в папку Diagnostics/Updates с длительностью каждого шага, чтобы причину сбоя можно было установить по файлу.

### English

Reliable updates: the installer finds the real application folder even when launched from a disk image or a temporary copy, waits for the real exit, never leaves you without a running Dictum and never hangs in the update window; every step is recorded in diagnostics.

- If Dictum was opened straight from the disk image or copied without Finder, macOS runs it from a temporary copy; the update used to quit the app, fail to replace it and relaunch nothing. The installer now resolves the real application folder and, when running from a disk image or a folder without write access, tells you in advance to drag Dictum Nothy to Applications.
- The replacement waits for the old version to actually exit instead of one second; if the app does not quit on its own it is terminated after 5-10 seconds. On any replacement failure the previous version is put back and relaunched, and the new one is opened only while the backup copy still exists.
- The update window no longer stays stuck on "Installing": every check (signature, version, extraction) is time-limited, install errors are always shown with a Retry button, and if the app did not restart the window says so after 70 seconds and can be closed.
- Update diagnostics: check, download, extraction, signature check, install and exit are recorded in Diagnostics/Updates with the duration of each step, so a failure can be traced from the file.

### Español

Actualizaciones fiables: el instalador encuentra la carpeta real de la aplicación aunque se haya abierto desde una imagen de disco o una copia temporal, espera la salida real, nunca te deja sin un Dictum en marcha y nunca se queda colgado en la ventana de actualización; cada paso se registra en los diagnósticos.

- Si Dictum se abría directamente desde la imagen de disco o se copiaba sin Finder, macOS lo ejecuta desde una copia temporal; la actualización cerraba la aplicación, no podía reemplazarla y no relanzaba nada. Ahora el instalador localiza la carpeta real de la aplicación y, al ejecutarse desde una imagen de disco o una carpeta sin permiso de escritura, avisa de antemano que hay que arrastrar Dictum Nothy a Aplicaciones.
- El reemplazo espera a que la versión anterior salga de verdad en lugar de un segundo; si la aplicación no se cierra sola, se termina a los 5-10 segundos. Ante cualquier fallo del reemplazo, la versión anterior vuelve a su sitio y se relanza, y la nueva se abre solo mientras la copia de seguridad siga intacta.
- La ventana de actualización ya no se queda bloqueada en «Instalando»: cada comprobación (firma, versión, extracción) tiene un tiempo límite, los errores de instalación siempre se muestran con un botón «Reintentar» y, si la aplicación no se reinició, la ventana lo indica a los 70 segundos y se puede cerrar.
- Diagnóstico de actualizaciones: la comprobación, la descarga, la extracción, la verificación de firma, la instalación y la salida se registran en Diagnostics/Updates con la duración de cada paso, para poder rastrear un fallo desde el archivo.

## 2.1.94 — 2026-10-29

### Русский

Перенос панели всегда завершается после отпускания мыши, даже если страница не ответила; неудачное распознавание можно повторить; промпты и сниппеты сохраняются по одной записи, импорт резервной копии идёт одним шагом.

- Если ответ страницы о завершении переноса терялся, панель продолжала считаться перетаскиваемой и вся её область перехватывала клики. Теперь перенос завершается нативно через треть секунды после отпускания кнопки, а поздние ответы страницы игнорируются. Добавлена трасса, какое окно принимает клики.
- Сохранение настроек больше не держит главный поток во время записи на диск: перенос, прилипание и положение панели не подвисают при одновременном изменении настроек или импорте.
- Если распознавание не удалось, запись сохраняется две минуты и в сообщении об ошибке есть кнопка «Повторить». Отброшенная запись больше не попадает в движок.
- Промпты и сниппеты из Настроек и панелей сохраняются по одной записи: два открытых окна больше не затирают правки друг друга. Импорт резервной копии выполняется одним шагом под общими замками; при сбое отчёт в папке восстановления перечисляет заменённые разделы.

### English

Panel drags always finish after the mouse is released even if the page did not reply; a failed recognition can be retried; prompts and snippets save one record at a time; backup import runs as one step.

- If the page's drag-end reply was lost, the panel stayed in drag mode and its whole area swallowed clicks. The drag now ends natively a third of a second after the button is released, and late page replies are ignored. A trace records which window takes clicks.
- Saving settings no longer holds the main thread during disk writes: drag, attach and panel placement do not stall while settings change or an import runs.
- When recognition fails, the recording is kept for two minutes and the error message offers Retry. A discarded recording no longer reaches the engine.
- Prompts and snippets from Settings and the panels save one record at a time: two open windows no longer overwrite each other. Backup import runs as one step under shared locks; on failure the recovery folder lists the replaced sections.

### Español

El arrastre del panel siempre termina al soltar el ratón aunque la página no responda; un reconocimiento fallido se puede reintentar; los prompts y fragmentos se guardan de uno en uno; la importación de la copia de seguridad se ejecuta en un solo paso.

- Si se perdía la respuesta de la página al terminar el arrastre, el panel seguía en modo arrastre y toda su área capturaba los clics. Ahora el arrastre termina de forma nativa un tercio de segundo después de soltar el botón y las respuestas tardías se ignoran. Se añadió un registro de qué ventana recibe los clics.
- Guardar los ajustes ya no retiene el hilo principal durante la escritura en disco: el arrastre, el acople y la posición del panel no se congelan mientras cambian los ajustes o se importa.
- Si el reconocimiento falla, la grabación se conserva dos minutos y el mensaje de error ofrece Reintentar. Una grabación descartada ya no llega al motor.
- Los prompts y fragmentos de Ajustes y de los paneles se guardan de uno en uno: dos ventanas abiertas ya no se sobrescriben. La importación de la copia de seguridad se ejecuta en un solo paso con bloqueos compartidos; si falla, la carpeta de recuperación enumera las secciones reemplazadas.

## 2.1.93 — 2026-10-29

### Русский

Сохранность текста и файлов: исправление раскладки больше не стирает начало текста, Enter на «Отмена» не удаляет, ответ AI не затирает ваши правки; надёжнее окна, звук прилипания, диктовка и обновления.

- Автоисправление раскладки после паузы, тире, кавычек или длинного текста меняло не тот участок и могло удалить начало. Теперь оно сверяет своё место в тексте и при сомнении пропускает исправление.
- Enter на кнопке «Отмена» в диалогах удаления подтверждал удаление. Теперь Enter действует на ту кнопку, где стоит фокус.
- Ответ AI, выбранный промпт и восстановление после ошибки затирали текст, который вы дописали во время ожидания. Теперь ваши правки сохраняются.
- Редактор скриншотов: позднее сохранение предыдущего снимка могло подменить, удалить или закрыть новый. Каждое действие теперь проверяет, что снимок не сменился.
- Повреждённый или нечитаемый файл настроек, промптов или сниппетов больше не перезаписывается значениями по умолчанию: оригинал сохраняется в копию, запись блокируется. Редакторы промптов и сниппетов не закрываются при ошибке сохранения.
- Установка обновления во время диктовки или с открытой панелью теперь отклоняется с подсказкой, в том числе из меню в строке состояния. Отмена загрузки срабатывает сразу, размер загрузки ограничен.
- Панель: быстрое закрытие и повторное открытие больше не оставляет пустое или невидимое окно; открытие из Dock проходит штатный показ; звук прилипания звучит ровно один раз в момент прилипания и не звучит при отрыве.
- Диктовка: длинные записи больше не теряются из-за фиксированного таймаута распознавания; запись ограничена 30 минутами с уведомлением; сбой резервного движка сообщается как ошибка, а не как пустой результат; громкость восстанавливается при выходе и на том же устройстве.
- AI: русские буквы на стыке сетевых пакетов не превращаются в знаки вопроса, оборванный ответ не принимается за готовый, отмена действует только на отменённый запрос.
- Исправление выделения двойным Shift не вставляет старый результат в другое поле, если вы кликнули в другое место, и возвращает раскладку при отказе.

### English

Text and file safety: layout correction no longer deletes the start of your text, Enter on Cancel never deletes, an AI answer never overwrites your edits; more reliable windows, attach sound, dictation and updates.

- Layout auto-correction after a pause, a dash, quotes or a long text could replace the wrong span and delete the beginning. It now re-anchors itself and skips the correction when unsure.
- Enter on the Cancel button in delete dialogs confirmed the deletion. Enter now acts on the focused button only.
- An AI answer, a chosen prompt or an error recovery overwrote text you typed while waiting. Your edits are kept now.
- Screenshot editor: a late save of the previous image could replace, delete or close the new one. Every action now checks that the image has not changed.
- A corrupt or unreadable settings, prompts or snippets file is no longer overwritten with defaults: the original is preserved and writes are refused. Prompt and snippet editors stay open when saving fails.
- Installing an update during dictation or with the input panel open is now refused with a hint, including from the menu bar menu. Cancelling a download takes effect immediately and downloads are size-capped.
- Panel: a fast close and reopen no longer leaves an empty or invisible window; opening from the Dock uses the normal reveal; the attach sound plays exactly once at the moment of attaching and never on detach.
- Dictation: long recordings are no longer lost to a fixed recognition timeout; recording is capped at 30 minutes with a notice; a fallback engine failure is reported as an error instead of an empty result; volume is restored on quit and on the same device.
- AI: Cyrillic letters split across network packets no longer turn into replacement characters, a truncated answer is not accepted as complete, and cancel affects only the cancelled request.
- Double-Shift selection correction no longer types a stale result into another field after you clicked elsewhere, and restores the layout when refused.

### Español

Seguridad del texto y los archivos: la corrección de distribución ya no borra el inicio del texto, Intro en Cancelar nunca elimina, una respuesta de IA no sobrescribe tus cambios; ventanas, sonido de acople, dictado y actualizaciones más fiables.

- La corrección automática de distribución tras una pausa, un guion, comillas o un texto largo podía reemplazar el fragmento equivocado y borrar el inicio. Ahora verifica su posición y omite la corrección si hay dudas.
- Intro en el botón Cancelar de los diálogos de borrado confirmaba el borrado. Ahora Intro actúa solo sobre el botón enfocado.
- Una respuesta de IA, un prompt elegido o la recuperación tras un error sobrescribían el texto escrito mientras esperabas. Ahora se conservan tus cambios.
- Editor de capturas: un guardado tardío de la imagen anterior podía reemplazar, borrar o cerrar la nueva. Cada acción comprueba ahora que la imagen no cambió.
- Un archivo de ajustes, prompts o fragmentos dañado o ilegible ya no se sobrescribe con valores por defecto: el original se conserva y la escritura se rechaza. Los editores de prompts y fragmentos no se cierran si falla el guardado.
- Instalar una actualización durante el dictado o con el panel abierto ahora se rechaza con un aviso, también desde el menú de la barra de estado. Cancelar una descarga surte efecto de inmediato y las descargas tienen un límite de tamaño.
- Panel: cerrar y reabrir rápido ya no deja una ventana vacía o invisible; abrir desde el Dock usa la presentación normal; el sonido de acople suena exactamente una vez al acoplar y nunca al despegar.
- Dictado: las grabaciones largas ya no se pierden por un tiempo de espera fijo del reconocimiento; la grabación se limita a 30 minutos con aviso; un fallo del motor de respaldo se informa como error y no como resultado vacío; el volumen se restaura al salir y en el mismo dispositivo.
- IA: las letras cirílicas divididas entre paquetes de red ya no se convierten en signos de sustitución, una respuesta truncada no se acepta como completa y cancelar afecta solo a la solicitud cancelada.
- La corrección de selección con doble Shift ya no escribe un resultado antiguo en otro campo si hiciste clic en otro lugar, y restaura la distribución cuando se rechaza.

## 2.1.92 — 2026-10-28

### Русский

Новый звук прилипания панели: он звучит как пара к звуку отлипания.

- Когда панель прилипает обратно к верхнему краю, звучит тот же звук, что при отлипании, только ниже и чуть дольше, как «открыл — закрыл».

### English

A new panel attach sound that pairs with the detach sound.

- When the panel attaches back to the top edge it plays the detach sound, only lower and slightly longer, like an open–close pair.

### Español

Un nuevo sonido al acoplar el panel que hace pareja con el sonido al despegarlo.

- Cuando el panel vuelve a acoplarse al borde superior suena el mismo sonido que al despegarlo, solo que más grave y algo más largo, como un par abrir–cerrar.

## 2.1.91 — 2026-10-28

### Русский

Переключатель раскладки сам исправляет заметно больше слов и реже ошибается, исключения задаются парой «Было → Стало», а выученные слова теперь видны. Панель Dictum можно перетаскивать, диктовка быстрее под нагрузкой.

- Раскладка: на реальных исправлениях автоматическая замена справляется сама с 265 словами из 557 вместо 205, а ложных замен в обычном русском тексте стало почти вдвое меньше. Слова вроде «пдф», «сгенерировать», «дашборд», «субагенты» больше не портятся при наборе и возвращаются, если набраны в английской раскладке.
- Раскладка: адрес почты, набранный в русской раскладке, становится адресом (щты"пьфшдюсщь → ons@gmail.com); одиночная «Ю» между словами — знак «>»; 3в → 3d, 120и → 120b, 44зч → 44px; в начале строки /сд и Tab дают /cl.
- Исключения раскладки задаются двумя полями «Было» и «Стало»: «Стало» заполняется само. Противоречащие правила не сохраняются, а уже сохранённые помечаются «Не действует». Обычное слово (например «ту») сохраняется только после предупреждения. В исключениях можно использовать цифры и знаки: юутм → .env, /ку → /re.
- В реестре раскладки появилась вкладка «Выученные»: слова, которые Dictum выучил после двух одинаковых исправлений, можно увидеть и забыть. Исправления схлопываются по повторам, отмечено, что теперь исправляется само, а кнопка «В исключения» сохраняет исправление правилом.
- Двойной Shift после слова превращает русскую кавычку в @ и ; в $ (щты" → ons@), как и подсказывает клавиша; вопрос, запятая и двоеточие остаются.
- Панель Dictum можно перетащить за верхнюю строку: вдоль верхнего края, вниз в свободное положение или на другой монитор; у верхнего центра она примагничивается обратно, а место запоминается для каждого экрана.
- Диктовка остаётся быстрой и не теряет слова, когда Mac нагружен сборками и ему не хватает памяти; звук начала диктовки звучит один раз.
- Для обработки текста используется GPT-OSS 120B; в простое Dictum почти не тратит процессор, а замена раскладки укладывается в 60 мс и не задерживает клавиатуру.

### English

The layout switcher fixes noticeably more words on its own and errs less often, exceptions are set as a “Before → After” pair, and learned words are now visible. The Dictum panel can be dragged, and dictation is faster under load.

- Layout: on real corrections the automatic switch now handles 265 words out of 557 instead of 205, and false switches in ordinary Russian text dropped by almost half. Words such as «пдф», «сгенерировать», «дашборд», «субагенты» are no longer broken while typed and come back when typed in the English layout.
- Layout: an email address typed in the Russian layout becomes the address (щты"пьфшдюсщь → ons@gmail.com); a lone «Ю» between words is the “>” sign; 3в → 3d, 120и → 120b, 44зч → 44px; at the start of a line /сд and Tab give /cl.
- Layout exceptions are set with two fields, “Before” and “After”: “After” fills itself in. Contradicting rules are not saved, and ones already saved are marked “Inactive”. An ordinary word (such as «ту») is saved only after a warning. Exceptions may contain digits and signs: юутм → .env, /ку → /re.
- The layout registry has a new “Learned” tab: words Dictum learned after two identical corrections can be seen and forgotten. Corrections are grouped by repeats, marked when they are now fixed automatically, and the “To exceptions” button saves a correction as a rule.
- Double Shift after a word turns the Russian quote into @ and ; into $ (щты" → ons@), as the key says; a question mark, comma and colon stay.
- The Dictum panel can be dragged by its top row: along the top edge, down into a free position or to another display; near the top centre it snaps back, and its place is remembered for every screen.
- Dictation stays fast and keeps every word when the Mac is busy with builds and short of memory; the dictation start sound plays once.
- Text processing uses GPT-OSS 120B; Dictum barely uses the processor when idle, and a layout switch fits in 60 ms without holding up the keyboard.

### Español

El cambio de distribución corrige solo bastantes más palabras y se equivoca menos, las excepciones se definen como un par «Antes → Después» y las palabras aprendidas ahora son visibles. El panel de Dictum se puede arrastrar y el dictado es más rápido bajo carga.

- Distribución: en correcciones reales el cambio automático resuelve 265 palabras de 557 en lugar de 205, y los cambios erróneos en texto ruso normal bajaron casi a la mitad. Palabras como «пдф», «сгенерировать», «дашборд», «субагенты» ya no se estropean al escribirlas y vuelven si se escriben en la distribución inglesa.
- Distribución: una dirección de correo escrita en la distribución rusa se convierte en la dirección (щты"пьфшдюсщь → ons@gmail.com); una «Ю» suelta entre palabras es el signo «>»; 3в → 3d, 120и → 120b, 44зч → 44px; al inicio de una línea /сд y Tab dan /cl.
- Las excepciones de distribución se definen con dos campos, «Antes» y «Después»: «Después» se rellena solo. Las reglas contradictorias no se guardan y las ya guardadas se marcan «Inactiva». Una palabra común (como «ту») se guarda solo tras un aviso. Las excepciones admiten cifras y signos: юутм → .env, /ку → /re.
- El registro de distribución tiene una nueva pestaña «Aprendidas»: las palabras que Dictum aprendió tras dos correcciones iguales se pueden ver y olvidar. Las correcciones se agrupan por repeticiones, se marca cuándo ya se corrigen solas y el botón «A excepciones» guarda una corrección como regla.
- El doble Shift tras una palabra convierte la comilla rusa en @ y ; en $ (щты" → ons@), como indica la tecla; el signo de interrogación, la coma y los dos puntos se mantienen.
- El panel de Dictum se puede arrastrar por su fila superior: a lo largo del borde superior, hacia abajo a una posición libre o a otra pantalla; cerca del centro superior vuelve a acoplarse, y su lugar se recuerda en cada pantalla.
- El dictado sigue siendo rápido y no pierde palabras cuando el Mac está ocupado con compilaciones y le falta memoria; el sonido de inicio del dictado suena una vez.
- El procesamiento de texto usa GPT-OSS 120B; Dictum apenas usa el procesador en reposo, y el cambio de distribución cabe en 60 ms sin retener el teclado.

## 2.1.82 — 2026-10-15

### Русский

Снимки из истории вставляются картинкой, редактор скриншотов стал удобнее и быстрее, диктовка и улучшение текста запускаются быстрее, а у переключателя раскладки появились исключения для слов и фраз.

- Снимок, скопированный из истории, вставляется картинкой в чаты, редакторы и графические программы, а не только файлом в Finder. В строке каждого снимка появились кнопки редактирования и копирования ссылки на файл, а превью открывается кликом по значку глаза и закрывается повторным кликом.
- В редакторе скриншотов текст комментария снова выделяется мышью, а карточку перетаскивают за отдельную ручку. На узких снимках панель инструментов помещается целиком, а над ней больше не появляется красная плашка с ошибкой.
- Снимок области и распознавание текста с экрана запускаются быстрее. Редактор быстрее открывает и сохраняет большие снимки, тратит меньше памяти, а рисование на них стало плавнее.
- Диктовка начинается быстрее и не теряет начало речи, даже когда компьютер занят. Панель записи появляется быстрее, окончание фразы не обрезается, а звук одной записи не попадает в следующую.
- Улучшение текста отвечает быстрее: соединение с AI-сервисом используется повторно, что экономит примерно 0,1–0,3 секунды на каждом запросе, а перед автоматическим улучшением больше нет паузы.
- У переключателя раскладки появились исключения — слова и целые фразы вроде «plan b», которые он не трогает или всегда исправляет одинаково. Их можно добавить вручную в списке исключений, голосовой командой «Добавь в исключения» или сочетанием Shift + правый Command над словом. После двух одинаковых исправлений двойным Shift Nothy сама предложит добавить исключение, а список сохраняется даже после переустановки приложения.
- Переключатель лучше понимает одиночную букву по соседним словам: «пишу на rust b python» становится «пишу на rust и python», а «plan b» и «витамин c» остаются как есть. Двойной Shift над выделенным словом, уже набранным в другой раскладке, переводит его обратно вместо сообщения «Знак одинаков в обеих раскладках», а знак после слова исправляется вместе с ним (>hf? → Юра,).
- Если рядом работал другой переключатель раскладки, после его закрытия двойной Shift и автозамена Nothy снова включаются сами, без перезапуска приложения.
- Вкладка «Диктовки» в истории открывается сразу, не дожидаясь превью снимков. Список сохранённых заметок виден сразу, каждое изменение заметки сохраняет локальную резервную копию, а ошибка чтения больше не выглядит как пустая библиотека.
- Nothy больше не мешает Mac засыпать в простое: звуковое устройство освобождается после 15 секунд тишины. Забытый выбор области экрана закрывается сам через 3 минуты, а само приложение стало легче.

### English

Screenshots from the history paste as images, the screenshot editor is easier to use and faster, dictation and text improvement start sooner, and the layout switcher now supports exceptions for words and phrases.

- A screenshot copied from the history now pastes as an image into chats, editors and graphics apps, not only as a file in Finder. Each screenshot row has buttons to edit it and to copy a link to the file, and the preview opens with a click on the eye icon and closes with a second click.
- In the screenshot editor you can select comment text with the mouse again, and cards are moved by a separate handle. On narrow screenshots the toolbar fits completely, and a red error bar no longer appears above it.
- Area capture and on-screen text recognition start faster. The editor opens and saves large screenshots faster, uses less memory, and drawing on them is smoother.
- Dictation starts faster and no longer loses the beginning of your speech, even when the computer is busy. The recording panel appears sooner, the end of a phrase is not cut off, and audio from one recording no longer leaks into the next.
- Text improvement responds faster: the connection to the AI service is reused, saving roughly 0.1–0.3 seconds per request, and there is no longer a pause before automatic improvement.
- The layout switcher now has exceptions: words and whole phrases such as “plan b” that it leaves alone or always fixes the same way. You can add them manually in the exceptions list, with the voice command “Add to exceptions”, or with Shift + right Command over a word. After you fix a word the same way twice with a double Shift, Nothy offers to add an exception, and the list survives reinstalling the app.
- The switcher understands a lone letter better from the neighboring words: “пишу на rust b python” gets the Russian “и”, while “plan b” and “vitamin c” stay as they are. A double Shift over a selected word already typed in the other layout converts it back instead of saying the character is the same in both layouts, and a punctuation mark after the word is fixed together with it.
- If another layout switcher was running, Nothy’s double Shift and automatic correction turn back on by themselves once it is closed, without restarting the app.
- The Dictations tab in the history opens right away without waiting for screenshot previews. The list of saved notes is visible immediately, every note change keeps a local backup copy, and a read error no longer looks like an empty library.
- Nothy no longer keeps your Mac from sleeping when idle: the audio device is released after 15 seconds of silence. A forgotten screen area selection closes by itself after 3 minutes, and the app itself is lighter.

### Español

Las capturas del historial se pegan como imagen, el editor de capturas es más cómodo y rápido, el dictado y la mejora de texto arrancan antes, y el conmutador de distribución ahora admite excepciones para palabras y frases.

- Una captura copiada desde el historial se pega como imagen en chats, editores y programas gráficos, no solo como archivo en Finder. Cada fila de captura tiene botones para editarla y copiar el enlace al archivo, y la vista previa se abre con un clic en el icono del ojo y se cierra con otro clic.
- En el editor de capturas vuelves a poder seleccionar con el ratón el texto de los comentarios, y las tarjetas se mueven con un asa aparte. En capturas estrechas la barra de herramientas cabe entera y ya no aparece encima una franja roja de error.
- La captura de un área y el reconocimiento de texto en pantalla arrancan más rápido. El editor abre y guarda las capturas grandes más deprisa, usa menos memoria y dibujar sobre ellas es más fluido.
- El dictado empieza más rápido y ya no pierde el comienzo de lo que dices, incluso cuando el ordenador está ocupado. El panel de grabación aparece antes, el final de la frase no se corta y el audio de una grabación ya no pasa a la siguiente.
- La mejora de texto responde más rápido: la conexión con el servicio de IA se reutiliza, lo que ahorra unos 0,1–0,3 segundos por solicitud, y ya no hay una pausa antes de la mejora automática.
- El conmutador de distribución ahora tiene excepciones: palabras y frases enteras como «plan b» que no toca o que siempre corrige de la misma forma. Puedes añadirlas a mano en la lista de excepciones, con el comando de voz «Añadir a excepciones» o con Shift + Command derecho sobre una palabra. Después de corregir una palabra dos veces igual con un doble Shift, Nothy te propone añadir una excepción, y la lista se conserva aunque reinstales la aplicación.
- El conmutador entiende mejor una letra suelta a partir de las palabras vecinas: en «пишу на rust b python» la b se convierte en la «и» rusa, mientras que «plan b» y «vitamina c» se quedan como están. Un doble Shift sobre una palabra seleccionada ya escrita en la otra distribución la convierte de vuelta en lugar de decir que el carácter es igual en ambas distribuciones, y el signo de puntuación tras la palabra se corrige junto con ella.
- Si había otro conmutador de distribución en marcha, el doble Shift y la corrección automática de Nothy vuelven a activarse solos en cuanto se cierra, sin reiniciar la aplicación.
- La pestaña Dictados del historial se abre al instante sin esperar las vistas previas de las capturas. La lista de notas guardadas se ve de inmediato, cada cambio en una nota guarda una copia de seguridad local y un error de lectura ya no parece una biblioteca vacía.
- Nothy ya no impide que el Mac entre en reposo cuando está inactivo: el dispositivo de audio se libera tras 15 segundos de silencio. Una selección de área de pantalla olvidada se cierra sola a los 3 minutos, y la propia aplicación es más ligera.

## 2.1.47 — 2026-09-24

### Русский

Переключатель раскладки больше не портит длинные сообщения, работает во всех полях Nothy, понимает выделение в Chrome и учится на ваших исправлениях; распознавание текста с экрана больше не молчит при сбое.

- В длинных сообщениях переключатель больше не меняет окончания правильных слов («тут» → «тen») и по-прежнему исправляет слово, набранное не в той раскладке, в конце сообщения.
- Двойной Shift сразу после автоматической замены больше не запрещает навсегда исправлять это слово, а пробел после слова остаётся на месте.
- Английское слово перед точкой или запятой остаётся английским (it. больше не превращается в «шею»).
- Двойной Shift меняет раскладку выделенного слова в Chrome и приложениях на Electron, а короткое нажатие правого Command забирает оттуда выделенный текст вместо выбора области экрана.
- Распознавание текста с экрана показывает «Распознаю текст…» и сообщает, если распознать не удалось; при сбое системного распознавания оно повторяется на процессоре и в свежем процессе, без перезапуска Nothy.
- Enter в редакторе скриншота больше не отправляет текст панели, двойной правый Command в заметках улучшает саму заметку, а подписи внизу панели переведены на все языки.
- Двойной Shift и автоматическое переключение раскладки работают во всех полях Nothy: заметках, сниппетах, поиске, настройках и комментариях к скриншотам.
- Переключатель запоминает слова, которые вы дважды одинаково исправили двойным Shift, и дальше меняет их сам.
- Переключатель узнаёт больше: термины вроде PWA, CRM, SDD и названия моделей, команды Claude Code прямо при наборе (/ьщв → /mod), «и» после английского слова, запятую у слова, залипший Shift, заглавные Э, Ж, Б, Х, Ю, английские сокращения вроде I'm, знак доллара после суммы и вопрос в конце слова.
- В настройках можно выбрать модель OpenRouter по умолчанию, в том числе DeepSeek V4.1 Flash.

### English

The layout switcher no longer damages long messages, works in every Nothy field, understands selections in Chrome and learns from your corrections; screen text recognition no longer fails silently.

- In long messages the switcher no longer changes the endings of correct words and still fixes a word typed in the wrong layout at the end of the message.
- A double Shift right after an automatic correction no longer stops that word from ever being fixed again, and the space after the word stays.
- An English word before a period or comma stays English (it. no longer turns into Russian).
- A double Shift converts a selected word in Chrome and Electron apps, and a short right Command tap takes the selected text from them instead of starting a screen capture.
- Screen text recognition shows “Recognizing text…” and tells you when recognition failed; if the system recognizer fails it retries on the CPU and in a fresh process, without restarting Nothy.
- Enter in the screenshot editor no longer sends the panel text, a double right Command in notes improves the note itself, and the labels at the bottom of the panel are translated into every language.
- Double Shift and automatic layout switching work in every Nothy field: notes, snippets, search, settings and screenshot comments.
- The switcher remembers words you fixed the same way twice with a double Shift and converts them by itself from then on.
- The switcher recognizes more: terms such as PWA, CRM, SDD and model names, Claude Code commands while you type them, a lone letter after an English word, a comma glued to a word, a stuck Shift, capital letters on symbol keys, English contractions such as I'm, a dollar sign after an amount and a question mark after a word.
- Settings let you choose the default OpenRouter model, including DeepSeek V4.1 Flash.

### Español

El conmutador de distribución ya no estropea los mensajes largos, funciona en todos los campos de Nothy, entiende las selecciones en Chrome y aprende de tus correcciones; el reconocimiento de texto en pantalla ya no falla en silencio.

- En los mensajes largos el conmutador ya no cambia las terminaciones de palabras correctas y sigue corrigiendo una palabra escrita con la distribución equivocada al final del mensaje.
- Un doble Shift justo después de una corrección automática ya no impide para siempre corregir esa palabra, y el espacio después de la palabra se conserva.
- Una palabra inglesa antes de un punto o una coma sigue en inglés (it. ya no se convierte en ruso).
- Un doble Shift convierte una palabra seleccionada en Chrome y en apps Electron, y una pulsación corta del Command derecho toma de ellas el texto seleccionado en lugar de iniciar una captura de pantalla.
- El reconocimiento de texto en pantalla muestra «Reconociendo el texto…» y avisa si no se pudo reconocer; si el reconocedor del sistema falla, se reintenta en la CPU y en un proceso nuevo, sin reiniciar Nothy.
- Enter en el editor de capturas ya no envía el texto del panel, un doble Command derecho en las notas mejora la propia nota y las etiquetas de la parte inferior del panel están traducidas a todos los idiomas.
- El doble Shift y el cambio automático de distribución funcionan en todos los campos de Nothy: notas, fragmentos, búsqueda, ajustes y comentarios de capturas.
- El conmutador recuerda las palabras que corregiste dos veces de la misma forma con un doble Shift y a partir de entonces las convierte solo.
- El conmutador reconoce más: términos como PWA, CRM, SDD y nombres de modelos, comandos de Claude Code mientras los escribes, una letra suelta después de una palabra inglesa, una coma pegada a una palabra, un Shift atascado, mayúsculas en teclas de símbolos, contracciones inglesas como I'm, el signo de dólar tras un importe y el signo de interrogación tras una palabra.
- En los ajustes puedes elegir el modelo de OpenRouter predeterminado, incluido DeepSeek V4.1 Flash.

## 2.1.39 — 2026-09-18

### Русский

Открытая панель больше не пропускает клики в окно под ней после того, как приложение на пару секунд было занято.

- Если приложение хотя бы раз задерживалось на две секунды (диалог, долгая операция, сон и пробуждение Mac), панель навсегда застывала в режиме «пропускать клики»: щелчок по тексту уходил в браузер под ней, а клик снаружи не закрывал панель. Теперь такая пауза пропускает одну проверку курсора, и панель продолжает принимать клики.

### English

The open panel no longer lets clicks fall through to the window beneath it after the app was busy for a couple of seconds.

- If the app was ever stalled for two seconds (a dialog, a long operation, the Mac sleeping and waking), the panel froze in click-through mode for good: a click on the text went to the browser beneath it and a click outside no longer closed the panel. Such a pause now skips a single cursor check and the panel keeps accepting clicks.

### Español

El panel abierto ya no deja pasar los clics a la ventana de debajo después de que la aplicación estuviera ocupada un par de segundos.

- Si la aplicación se quedaba bloqueada dos segundos aunque fuera una vez (un diálogo, una operación larga, el Mac durmiendo y despertando), el panel se congelaba para siempre dejando pasar los clics: un clic en el texto iba al navegador de debajo y un clic fuera ya no cerraba el panel. Ahora esa pausa solo omite una comprobación del cursor y el panel sigue aceptando clics.

## 2.1.38 — 2026-09-17

### Русский

Панель диктовки открывается заметно быстрее, запись и промпт поверх открытого текста больше не сворачивают окно, Enter после удачной вставки закрывает панель молча.

- Диктовка по удержанию клавиши открывает панель примерно на 110 мс быстрее и без рывков: показ больше не ждёт кадр у скрытого окна, отрисовку по-прежнему гарантирует система (замер по трассе: от нажатия до панели 324 мс было, 211 мс стало).
- Додиктовка и голосовой промпт поверх уже открытого текста не сворачивают панель в маленькую плашку: запись, распознавание и ответ AI показываются строкой в шапке, поле и кнопки остаются на месте.
- Enter закрывает панель молча, если текст действительно вставлен в приложение; уведомление «Текст скопирован» остаётся для случая, когда вставить было некуда и текст ушёл только в буфер обмена.
- Подсказка распознавания текста читается «Выделите область для захвата текста», а заголовок «Улучшить через AI?» на экранах с вырезом прижат к левому краю панели.

### English

The dictation panel opens noticeably faster, recording or prompting over existing text no longer collapses the window, and Enter after a successful paste closes the panel quietly.

- Holding the dictation key brings the panel up about 110 ms sooner and without jitter: the show no longer waits for a frame from a hidden window, while painting is still guaranteed (traced: 324 ms from key press before, 211 ms now).
- Dictating more text or a voice prompt over an already open panel no longer shrinks it to a small pill: recording, recognition and the AI answer appear in the header line while the field and buttons stay put.
- Enter closes the panel quietly when the text really was pasted into the app; the “Text copied” notice stays for the case where there was nowhere to paste and the text only reached the clipboard.
- The text-capture hint now reads “Select an area to capture text”, and the “Enhance with AI?” caption hugs the left edge of the panel on screens with a cutout.

### Español

El panel de dictado se abre notablemente más rápido, grabar o dictar una instrucción sobre el texto abierto ya no colapsa la ventana y Enter tras un pegado correcto cierra el panel en silencio.

- Mantener la tecla de dictado abre el panel unos 110 ms antes y sin saltos: la aparición ya no espera un fotograma de una ventana oculta y el pintado sigue garantizado (medido: 324 ms desde la pulsación antes, 211 ms ahora).
- Dictar más texto o una instrucción de voz sobre el panel ya abierto deja de encogerlo a una píldora: la grabación, el reconocimiento y la respuesta de la IA se muestran en la línea de cabecera y el campo y los botones no se mueven.
- Enter cierra el panel en silencio cuando el texto se pegó de verdad en la aplicación; el aviso “Texto copiado” queda para cuando no había dónde pegar y el texto solo llegó al portapapeles.
- La pista de captura de texto dice ahora “Selecciona un área para capturar texto”, y el rótulo “¿Mejorar con IA?” se pega al borde izquierdo del panel en pantallas con muesca.

## 2.1.34 — 2026-09-16

### Русский

Двойной правый ⌘ снова улучшает текст, уведомления в одну строку по центру, OCR по тапу копирует текст и отменяется любым жестом, точнее правит раскладку по двойному Shift.

- Двойной правый ⌘ в открытой панели снова улучшает её текст (подпись «Улучшаю…»); вне панели по-прежнему исправляет раскладку по настройке.
- Одиночный тап правого ⌘ распознаёт выбранную область и кладёт текст в буфер обмена с уведомлением «Текст скопирован»; панель не открывается. Крестик выбора отменяется повторным тапом, клавишей диктовки или закрытием панели.
- Уведомления и подсказки в одну строку без кнопки «Подробнее»: у чёлки текст делится на два крыла («Выделите область» | «для скриншота», «Текст» | «скопирован»), на мониторах без чёлки — по центру; длинные уведомления раскрываются сразу с плавной анимацией.
- Мониторы без чёлки: индикатор распознавания и ответа по центру без точек, подпись и таймер записи дальше от краёв, волна по центру, шапка панели и поле ввода ближе к краям.
- Голосовой промпт: во время распознавания подпись «Распознаю…», затем кусок надиктованного промпта; «Улучшаю…» только у улучшайзера.
- Двойной Shift: одиночные знаки следуют клавише, смешанное слово в поле Dictum исправляется по хвосту, ручная замена отменяется своим же жестом, отказы записываются в реестр.
- Двойной Shift читает слово перед курсором через Accessibility, когда журнал клавиш пуст, переводит слово, набранное в другой раскладке, и при выделении возвращается к правилу клавиши.
- Иностранные слова по умолчанию подсвечиваются жёлтым. Бровь на мониторах без чёлки по-прежнему появляется по наведению.

### English

Double Right ⌘ enhances text again, one-line centred notices, tap-to-OCR copies text and cancels on any other gesture, more precise double-Shift layout repair.

- Double Right ⌘ inside the open panel enhances its text again (“Improving…”); outside the panel it still repairs the keyboard layout per the setting.
- A single Right ⌘ tap recognizes the selected region and copies the text with a “Text copied” notice; the panel stays closed. The crosshair is cancelled by another tap, the dictation key or closing the panel.
- Notices and hints on one line without a “Details” button: beside the notch the text is split across the two wings, on screens without a notch it is centred; long notices open at once with a smooth animation.
- Screens without a notch: the recognition and answer indicator is centred without dots, the recording label and timer sit further from the edges, the wave is centred, the panel header and text field reach closer to the edges.
- Voice prompt: “Recognizing…” while the engine works, then a snippet of what you dictated; “Improving…” belongs to the enhancer only.
- Double Shift: lone signs follow the key, a mixed word in the Dictum field is fixed by its tail, a manual retype is undone by the same gesture, refusals are recorded in the registry.
- Double Shift reads the word before the caret through Accessibility when the key journal is empty, converts a word typed in the other layout, and falls back to the key rule for a selection.
- Foreign words are highlighted in yellow by default. The brow on screens without a notch still appears on hover.

### Español

⌘ derecha doble vuelve a mejorar el texto, avisos de una línea centrados, el OCR con un toque copia el texto y se cancela con cualquier gesto, corrección de distribución con doble Shift más precisa.

- ⌘ derecha doble en el panel abierto vuelve a mejorar su texto (“Mejorando…”); fuera del panel sigue corrigiendo la distribución según el ajuste.
- Un toque de ⌘ derecha reconoce la zona seleccionada y copia el texto con el aviso “Texto copiado”; el panel no se abre. La cruz se cancela con otro toque, la tecla de dictado o al cerrar el panel.
- Avisos y pistas en una línea sin botón “Detalles”: junto al notch el texto se reparte en las dos alas, en pantallas sin notch va centrado; los avisos largos se abren de inmediato con animación suave.
- Pantallas sin notch: el indicador de reconocimiento y respuesta va centrado sin puntos, la etiqueta y el temporizador de grabación quedan más lejos de los bordes, la onda va centrada, la cabecera y el campo de texto llegan más cerca de los bordes.
- Prompt de voz: “Reconociendo…” mientras trabaja el motor y luego un fragmento de lo dictado; “Mejorando…” solo para el mejorador.
- Doble Shift: los signos sueltos siguen la tecla, una palabra mixta en el campo de Dictum se corrige por su cola, un reemplazo manual se deshace con el mismo gesto, los rechazos se registran.
- Doble Shift lee la palabra antes del cursor mediante Accesibilidad cuando el registro de teclas está vacío, convierte una palabra escrita en la otra distribución y vuelve a la regla de la tecla con una selección.
- Las palabras extranjeras se resaltan en amarillo por defecto. La ceja en pantallas sin notch sigue apareciendo al pasar el cursor.

## 2.1.27 — 2026-09-16

### Русский

Голосовой промпт по правому ⌘ работает всегда и открывается мгновенно, OCR по тапу приносит текст в Dictum, компактные статусы у чёлки и новая вкладка «Интерфейс».

- Удержание правого ⌘ всегда записывает голосовой промпт: панель появляется сразу в виде записи, выделенный текст в любом приложении становится контекстом, без выделения промпт выполняется как вопрос.
- Одиночный тап правого ⌘ выбирает область экрана для распознавания, и распознанный текст открывается в Dictum. С выделенным текстом тап переносит выделение в панель.
- Пока готовится ответ на голосовой промпт, в строке состояния виден кусок надиктованного промпта; распознавание и ответ показываются одним статусом.
- Компактные статусы по бокам чёлки: запись, промпт, распознавание и уведомления помещаются в одну строку. Новая вкладка «Настройки → Интерфейс»: компактный или полный вид статусов, язык, вид основного окна и бровь на экранах без чёлки.
- Единая высота статусов, широкая волна записи, распознавание и ответ — волна из семи точек, длинные уведомления раскрываются по наведению. На мониторах без чёлки волна по центру, таймер справа; таймер одного размера с подписью.
- Новый красный акцент записи и ошибок. Иностранные слова по умолчанию подсвечиваются жёлтым.
- После закрытия редактора скриншотов панель Dictum больше не всплывает. Панели заметок, сниппетов и истории открываются на экране активного окна. Исправлены отступы текста в окне обновления и пояснении разрешений.

### English

The Right ⌘ voice prompt always works and opens instantly, tap-to-OCR brings text into Dictum, compact statuses beside the notch and a new Interface tab.

- Holding Right ⌘ always records a voice prompt: the panel opens straight into the recording view, selected text in any app becomes the context, and without a selection the prompt runs as a question.
- A single Right ⌘ tap selects a screen region for OCR and the recognized text opens in Dictum. With a selection, the tap imports it into the panel.
- While a voice prompt is being answered, the status line shows a snippet of what you dictated; recognition and the answer share one status.
- Compact statuses beside the notch: recording, prompt, recognition and notices fit in a single row. New Settings → Interface tab: compact or standard statuses, language, main window view and the brow on screens without a notch.
- Unified status height, a wider recording wave, a seven-dot wave for recognition and answers, long notices expand on hover. On screens without a notch the wave is centered with the timer on the right; the timer matches the label size.
- A new red accent for recording and errors. Foreign words are highlighted in yellow by default.
- Closing the screenshot editor no longer pops up the Dictum panel. Notes, snippets and history open on the active window’s display. Text spacing in the update window and the permissions hint is fixed.

### Español

El prompt de voz con ⌘ derecha siempre funciona y se abre al instante, el OCR con un toque trae el texto a Dictum, estados compactos junto al notch y una nueva pestaña Interfaz.

- Mantener ⌘ derecha siempre graba un prompt de voz: el panel se abre directamente en modo grabación, el texto seleccionado en cualquier app se usa como contexto y sin selección el prompt se ejecuta como pregunta.
- Un toque de ⌘ derecha selecciona una zona de pantalla para OCR y el texto reconocido se abre en Dictum. Con texto seleccionado, el toque lo importa al panel.
- Mientras se prepara la respuesta a un prompt de voz, la línea de estado muestra un fragmento de lo dictado; el reconocimiento y la respuesta comparten un solo estado.
- Estados compactos junto al notch: grabación, prompt, reconocimiento y avisos caben en una sola fila. Nueva pestaña Ajustes → Interfaz: estados compactos o estándar, idioma, vista de la ventana principal y la ceja en pantallas sin notch.
- Altura uniforme de los estados, onda de grabación más ancha, onda de siete puntos para reconocimiento y respuestas, avisos largos se despliegan al pasar el cursor. En pantallas sin notch la onda va centrada con el temporizador a la derecha; el temporizador tiene el tamaño de la etiqueta.
- Nuevo acento rojo para grabación y errores. Las palabras extranjeras se resaltan en amarillo por defecto.
- Al cerrar el editor de capturas ya no aparece el panel de Dictum. Notas, fragmentos e historial se abren en la pantalla de la ventana activa. Se corrigen los márgenes del texto en la ventana de actualización y en la nota de permisos.

## 2.1.14 — 2026-09-15

### Русский

Более компактные панели, единый мягкий контур и быстрое появление без обрезания текста и кнопок.

- Единая гибридная форма панелей: короткие плашки имеют мягкий наклон, а высокие окна — плавно выпрямляющиеся боковые края.
- При переходе из записи и расшифровки в основное окно анимация больше не запускается повторно и не разрезает текст или кнопки.
- Поле ввода начинается с одной строки и растёт по мере набора. Запись, голосовой промпт, расшифровка и короткие уведомления используют одинаковую высоту.
- Тонкий контур стал темнее и плавно исчезает у верхнего края экрана. Отступы нижних кнопок основного окна стали аккуратнее.
- Первый запуск и окно обновления используют общий контур и быстрое появление. На экранах без чёлки они не оставляют лишний резерв под камеру.

### English

More compact panels, consistent soft curves, and fast opening without cutting through text or controls.

- Consistent hybrid panel shape: short panels have gently sloped sides, while taller windows smoothly transition to upright edges.
- Switching from recording or transcription to the main window no longer restarts the opening animation or cuts through text and controls.
- The input starts at one line and grows as you type. Recording, voice prompts, transcription and short notifications share the same height.
- The thin outline is darker and fades at the top of the screen. Spacing around the main window’s lower controls has been refined.
- Onboarding and the update window use the shared outline and fast opening. Displays without a notch no longer reserve unnecessary camera space in these panels.

### Español

Paneles más compactos, curvas suaves y uniformes y apertura rápida sin recortar texto ni controles.

- Forma híbrida uniforme: los paneles cortos tienen lados suavemente inclinados y las ventanas altas pasan gradualmente a bordes verticales.
- Al pasar de la grabación o transcripción a la ventana principal, la animación ya no se reinicia ni recorta texto o controles.
- El campo de entrada empieza con una línea y crece al escribir. La grabación, las instrucciones de voz, la transcripción y los avisos cortos tienen la misma altura.
- El contorno fino es más oscuro y se desvanece en el borde superior de la pantalla. Se han ajustado los márgenes de los controles inferiores.
- La configuración inicial y la ventana de actualización usan el contorno y la apertura rápida comunes. En pantallas sin muesca no reservan espacio innecesario para la cámara.

## 2.1.11 — 2026-09-14

### Русский

Плавное раскрытие панели, новый экран обновления и аккуратный интерфейс на дисплеях с чёлкой и без неё.

- Панель открывается одним движением: убрано краткое появление и втягивание лишней плашки под чёлкой перед основным окном.
- Новый экран обновления: версии, описание изменений и ход загрузки собраны в одной карточке; установка доступна после загрузки и проверки пакета.
- Дисплеи без выреза: основная панель, запись и настройки используют пространство у верхней кромки без лишнего резерва под камеру. Размеры текста, волны и кнопок сохранены.
- Определение дисплея и контур: внешний монитор не наследует вырез ноутбука, а тонкая обводка панели и скруглений снова читается целиком.

### English

Smoother panel opening, a redesigned update window, and a refined interface on displays with or without a notch.

- The panel opens in one motion: removed the brief extra strip that appeared and retracted under the notch before the main window.
- Redesigned update window: versions, release notes and download progress share one card; installation becomes available after the package is downloaded and verified.
- Displays without a notch: the composer, recording panel and settings use the top edge without unnecessary camera space. Text, waveform and control sizes are preserved.
- Display detection and panel border: external monitors no longer inherit the laptop notch, and the thin outline stays consistent around the panel and its curves.

### Español

Apertura fluida del panel, una nueva ventana de actualización y una interfaz cuidada en pantallas con o sin muesca.

- El panel se abre en un solo movimiento: se ha eliminado la franja que aparecía y se retraía bajo la muesca antes de la ventana principal.
- Nueva ventana de actualización: versiones, novedades y progreso de descarga en una sola tarjeta; la instalación se habilita tras descargar y verificar el paquete.
- Pantallas sin muesca: el editor, la grabación y los ajustes aprovechan el borde superior sin reservar espacio innecesario para la cámara. Se mantienen los tamaños del texto, la onda y los controles.
- Detección de pantalla y borde: los monitores externos no heredan la muesca del portátil y el contorno fino se mantiene uniforme en el panel y sus curvas.

## 2.1.4 — 2026-09-14

### Русский

Панель диктовки снова открывается поверх полноэкранных приложений, даже когда они запущены после Dictum.

- Панель переставала появляться в полноэкранном режиме через некоторое время работы: она оставалась привязанной к рабочим столам, которые существовали при её первом показе, и не попадала в полноэкранные пространства, созданные позже.
- Панель сама проверяет, находится ли она на текущем рабочем столе, и переносит себя на него, если система оставила её в стороне.

### English

The dictation panel opens over fullscreen apps again, even ones started after Dictum.

- The panel stopped appearing in fullscreen after a while: it stayed bound to the Spaces that existed when it was first shown and never reached fullscreen Spaces created later.
- The panel checks whether it is on the current Space and moves itself there when the system left it behind.

### Español

El panel de dictado vuelve a abrirse sobre aplicaciones a pantalla completa, incluso las iniciadas después de Dictum.

- El panel dejaba de aparecer a pantalla completa después de un rato: quedaba ligado a los espacios que existían en su primera aparición y no llegaba a los espacios a pantalla completa creados después.
- El panel comprueba si está en el espacio actual y se traslada allí cuando el sistema lo dejó fuera.

## 2.1.3 — 2026-09-13

### Русский

Панель диктовки открывается поверх полноэкранных приложений, на мониторах без выреза чёлка показывается по наведению или всегда — по выбору, а текст вставляется туда, где стоит курсор.

- Панель диктовки выпадает поверх приложений в полноэкранном режиме на любом дисплее.
- На дисплеях без выреза чёлка показывается по наведению курсора к верхней кромке или всегда — настройка «Экраны без выреза» в Основных; в полноэкранном режиме там ничего не отвлекает.
- Уведомления и панель на дисплеях без выреза выпадают с верхней кромки без чёрного блока камеры и без подписи с версией.
- Клик вне панели закрывает её, не переключая на другое приложение и его рабочий стол.
- Текст вставляется в приложение, в которое поставлен курсор, пока панель открыта.
- Если при запросе разрешения на запись экрана macOS не показал диалог, приложение само открывает нужный раздел Настроек.
- Чёлка над реальным вырезом больше не двоится при переключении рабочих столов, а её края совпадают с краями панели.

### English

The dictation panel opens over fullscreen apps, on displays without a notch the brow appears on hover or stays put — your choice, and text is pasted where the caret is.

- The dictation panel drops down over fullscreen apps on any display.
- On displays without a notch the brow appears when the pointer touches the top edge or stays visible — the “Displays without a notch” setting in General; nothing shows there in fullscreen.
- Notices and the panel on displays without a notch drop from the top edge without the black camera block and without the version label.
- A click outside the panel closes it without switching to another app and its Space.
- Text is pasted into the app where the caret was placed while the panel stayed open.
- If macOS shows no dialog for the Screen Recording request, the app opens the right System Settings pane itself.
- The brow over a real notch no longer doubles when switching Spaces, and its corners match the panel’s.

### Español

El panel de dictado se abre sobre aplicaciones a pantalla completa, en pantallas sin muesca la ceja aparece al pasar el cursor o se queda fija — a elección, y el texto se pega donde está el cursor.

- El panel de dictado se despliega sobre aplicaciones a pantalla completa en cualquier pantalla.
- En pantallas sin muesca la ceja aparece cuando el puntero toca el borde superior o permanece visible — ajuste «Pantallas sin muesca» en General; a pantalla completa no aparece nada.
- Los avisos y el panel en pantallas sin muesca se despliegan desde el borde superior sin el bloque negro de la cámara y sin la etiqueta de versión.
- Un clic fuera del panel lo cierra sin cambiar a otra aplicación y su espacio.
- El texto se pega en la aplicación donde se colocó el cursor mientras el panel seguía abierto.
- Si macOS no muestra el diálogo al solicitar la grabación de pantalla, la aplicación abre por sí misma la sección correcta de Ajustes.
- La ceja sobre una muesca real ya no se duplica al cambiar de espacio, y sus esquinas coinciden con las del panel.

## 2.1.2 — 2026-09-13

### Русский

Автопереключение раскладки пересобрано по механике Caramba, двойной Shift и Enter работают как в классическом Dictum, уведомления и панель диктовки стали быстрее.

- Автопереключение раскладки решает и перепечатывает слово синхронно внутри перехватчика клавиш, без чтения окна через Accessibility: ранняя замена до пробела, парковка спорных коротких слов до соседа, курируемый словарь разработчика.
- Реестр ручных исправлений: каждый двойной Shift записывает слово, замену, контекст и вердикт ядра; обратный двойной Shift помечается как отмена.
- Двойной Shift сохраняет знаки, которые целевая раскладка умеет набирать: /сщьзфсе становится /compact, а не |compact; слова с ё снова перепечатываются.
- Enter при открытой панели отправляет текст независимо от того, какое окно держит клавиатуру; если вставить некуда, текст остаётся в буфере и панель закрывается.
- Панель диктовки показывается сразу при подтверждении удержания клавиши, все всплывающие уведомления длятся полторы секунды.
- Служба автоподъёма перезапускает приложение после падения WebKit, чтобы автопереключение не пропадало молча.

### English

Layout auto-switching rebuilt on the Caramba mechanics, double Shift and Enter behave like classic Dictum, notifications and the dictation panel got faster.

- Layout auto-switching now decides and retypes a word synchronously inside the key interceptor, without reading the window through Accessibility: early switch before the space, ambiguous short words wait for their neighbour, curated developer vocabulary.
- Manual correction registry: every double Shift records the word, its replacement, the context and the core verdict; a reverse double Shift is marked as a revert.
- Double Shift keeps punctuation the target layout can type: /сщьзфсе becomes /compact instead of |compact; words with ё retype again.
- Enter with the panel open submits the text no matter which window owns the keyboard; when there is nowhere to paste, the text stays in the clipboard and the panel closes.
- The dictation panel appears as soon as the key hold is confirmed, and every pop-up notice lasts one and a half seconds.
- A keep-alive service relaunches the application after a WebKit crash so layout switching never disappears silently.

### Español

El cambio automático de distribución se reconstruyó con la mecánica de Caramba, doble Shift y Enter funcionan como en Dictum clásico, y las notificaciones y el panel de dictado son más rápidos.

- El cambio automático de distribución decide y reescribe la palabra de forma síncrona dentro del interceptor de teclas, sin leer la ventana mediante Accesibilidad: cambio temprano antes del espacio, las palabras cortas ambiguas esperan a su vecina, vocabulario de desarrollador curado.
- Registro de correcciones manuales: cada doble Shift guarda la palabra, su reemplazo, el contexto y el veredicto del núcleo; un doble Shift inverso se marca como reversión.
- Doble Shift conserva los signos que la distribución de destino puede escribir: /сщьзфсе pasa a /compact y no a |compact; las palabras con ё vuelven a reescribirse.
- Enter con el panel abierto envía el texto sin importar qué ventana tenga el teclado; si no hay dónde pegar, el texto queda en el portapapeles y el panel se cierra.
- El panel de dictado aparece en cuanto se confirma la pulsación mantenida, y cada aviso emergente dura un segundo y medio.
- Un servicio de reinicio vuelve a lanzar la aplicación tras un fallo de WebKit para que el cambio de distribución no desaparezca en silencio.
