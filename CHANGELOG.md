# Whisperion · Changelog / История изменений

[Download for Windows / Скачать для Windows](https://github.com/shitprovider/Whisperion-Desktop/releases/latest/download/Whisperion-Setup.exe) · [English](README.md) · [Русский](README.ru.md)

The notes below describe each release at the time it shipped. Use the link above for the current installer. Only the latest stable release is listed for download.

Заметки отражают состояние программы на момент каждого выпуска. По ссылке выше доступен актуальный установщик. Для скачивания доступна последняя стабильная версия.

---

## Whisperion 2.6.0

### Русский

- **Обратная связь.** Откройте «О программе» → «Технические сведения» → «Сообщить о проблеме». Здесь можно описать любую неполадку. Проверьте сведения перед отправкой. При желании приложите события движка распознавания. Отчёт уйдёт через Netlify в закрытый репозиторий разработчиков на GitHub только после вашего нажатия. Вход не нужен. Если сервис недоступен, скопируйте отчёт.
- **Восстановление распознавания.** При сбое GigaAM приложение различает ошибки движка и модели. Если повреждены библиотеки transcribe.cpp и на компьютере есть проверенный архив, выберите «Восстановить движок». Приложение сохранит прежнюю папку. После восстановления запустите модель заново.
- **Личная копия.** Перед восстановлением настроек и словарей можно проверить состав копии. После восстановления приложение подскажет, что проверить на этом ПК. Последнее восстановление можно отменить.
- **Диктовка и файлы.** Обновили обработку записи и очереди вставки. Перед вставкой приложение проверяет окно назначения. При расшифровке длинных файлов ограничено ожидание ответа на каждую часть.
- **Обновление на Windows x64.** Список изменений теперь встроен в приложение. Обновитесь через «О программе» или запустите Whisperion-Setup.exe. Windows может показать предупреждение SmartScreen, поскольку у установщика нет подписи издателя.

### English

- **Feedback.** Open About → Technical details → Report a problem to report any issue. Review the details and choose whether to include recognition engine events. Only when you click Send report does Netlify forward the report to the developers’ private GitHub repository. No sign-in is required. If the service is unavailable, you can copy the report.
- **Speech recognition recovery.** When GigaAM fails to start, Whisperion distinguishes engine errors from model errors. If transcribe.cpp libraries are damaged and a verified local archive is available, choose Restore engine. Whisperion keeps the previous folder. Start the model again after the repair.
- **Personal backups.** Review the contents before restoring preferences and dictionaries. After the restore, Whisperion shows what to check on this PC. You can undo the most recent restore.
- **Dictation and files.** Updated recording and the paste queue. Whisperion checks the target window before pasting and limits the wait for each segment when transcribing long files.
- **Updating on Windows x64.** Release notes are now built into the app. Update from About or run Whisperion-Setup.exe. Windows SmartScreen may show a warning because the installer has no publisher signature.

---

## Whisperion 2.5.0

### Русский

- Боковое меню раскрывается при наведении на узкую панель или с клавиатуры. Страница остаётся на месте. Вкладки и выделение при навигации с клавиатуры стали единообразнее. Для прокрутки длинной страницы нажмите колёсико и ведите мышь вверх или вниз. Повторный щелчок или Esc остановит прокрутку. Назначенная на колёсико команда сохраняет приоритет.

#### История и виджет

- **Записи собраны по дням.** Нажмите на «Сегодня», чтобы сразу перейти ко вчерашним записям. У каждой даты виден счётчик. Длинную расшифровку можно развернуть, а щелчок по тексту копирует её целиком.
- **Плеер открывается прямо в записи.** Ползунок движется плавно, шкала остаётся на месте при смене цифр таймера. Если свернуть день, воспроизведение приостановится, а позиция сохранится.
- Повторное распознавание, его отмена и подробности ошибки доступны в строке записи. В меню «…» собраны сравнение с текущей моделью, экспорт текста и субтитров для видео и удаление.
- В разделе **«Хранение»** собраны ограничения по размеру, сроку и числу записей. Перед очисткой можно проверить, что будет удалено. Записи, поступившие во время подтверждения, сохранятся.
- **Повторная вставка из капсулы.** Поставьте курсор в нужное поле и нажмите значок буфера обмена. Если вставить текст некуда, в капсуле ненадолго появится значок предупреждения и оставит текст в очереди. Значок состояния теперь по центру капсулы.
- В развёрнутом виджете историю можно открыть без закрепления. По умолчанию список остаётся открытым при переходе в редактор, чтобы можно было скопировать несколько фраз подряд. Сворачивание по щелчку вне списка настраивается отдельно.

#### Диктовка, модели и текст

- В «Диктовке» выбор и проверка микрофона, резервные устройства и настройки тишины собраны по задачам. Видно, когда модель сама определяет язык и почему недоступен перевод. Горячие клавиши сгруппированы по действиям.
- У распознавания и постобработки теперь одинаково устроены карточки модели и её параметров. В каталоге разделены модели на этом ПК и доступные для загрузки. В строке можно выбрать формат весов, увидеть размер, рекомендацию CPU или GPU и результаты замеров. Нажмите на название для подробностей. Выбранная модель и модель в памяти отмечаются отдельно.
- В **«Заменах»** у каждого правила своя карточка. Над списком видно, сколько правил включено. Нажмите «Проверить правила» и введите пример, чтобы увидеть результат и число замен без диктовки.
- **Словарь** показывает, использует ли его текущая модель, какую подсказку получит Whisper и поместится ли она целиком. Из словаря и замен можно перейти к настройкам синхронизации.
- В **«Тексте и вставке»** разделены настройки вставки, копирования, очистки текста и редактуры. Подсказки объясняют, когда копируется вся очередь и когда Enter может отправить сообщение. На подключённом ПК видно, какая инструкция уйдёт на основной компьютер. Пресет можно подготовить заранее и проверить на примере.

#### Подключение и настройки

- На основном ПК запросите проверку обновлений в строке одного компьютера или нажмите **«Обновить несколько»**. Выберите нужные ПК или все доступные. В строке каждого ПК видны ход проверки, ожидание подтверждения, новая версия или причина ошибки. Каждый ПК сохраняет свои настройки установки и разрешения на синхронизацию.
- На подключённом ПК раздельно показаны поиск приглашения, подключение по адресу, доступные модели и обмен словарями. В «Агентах (MCP)» разрешения собраны отдельно.
- В **«Настройках»** параметры виджета, звука, приватности и приложения собраны по задачам. Свечение виджета можно увидеть сразу. На вкладке «Экспорт и импорт» можно сохранить в JSON настройки со словарями или только словари. Перед импортом можно проверить изменения.

**Установка.** Windows 10 и 11 x64. Обновитесь через «О программе» или запустите `Whisperion-Setup.exe`. Настройки и сопряжения сохранятся. Чтобы видеть подробный ход обновления по сети, обновите оба клиента и сетевой модуль через установщик на основном ПК. У установщика нет подписи издателя Windows, поэтому SmartScreen может показать предупреждение.

### English

- Hover over the narrow sidebar or use the keyboard to reveal section names without moving the page. Tabs and keyboard focus are more consistent. To scroll a long page, press the mouse wheel and move up or down. Click again or press Esc to stop. A shortcut assigned to the middle button takes priority.

#### History and widget

- **Recordings are grouped by day.** Click Today to jump to yesterday’s recordings. Each date shows a count. Expand long transcripts or click the text to copy the entire transcript.
- **Play recordings right in the list.** The playhead moves smoothly and the timeline stays put as the timer changes. Collapsing a day pauses playback and keeps your place.
- Retry transcription, cancel a retry or view error details in the recording’s row. Open the “…” menu to compare with the current model, export video transcripts and subtitles, or delete a recording.
- **Storage** brings together limits for size, age and recording count. Review what will be deleted before clearing history. Recordings added while you confirm are kept.
- **Retry a paste from the compact widget.** Place the cursor in a text field and click the clipboard icon. If no field can accept the text, the widget shows a brief warning and keeps the text queued. The status icon is now centered.
- Open history in the expanded widget without pinning it. By default, the list stays open when you switch to an editor so you can copy several phrases in a row. You can enable automatic closing on outside clicks.

#### Dictation, models and text

- **Dictation** groups microphone selection and testing, backup devices and silence detection. You can see when the model detects the language automatically and why translation is unavailable. Shortcuts are grouped by action.
- Speech recognition and post-processing now share a consistent layout for the active model and its settings. The library separates local models from available downloads. Choose a weight format and see its size, CPU or GPU recommendation and benchmarks in the row. Click the model name for details. The selected model and the one in memory are marked separately.
- **Replacements** gives each rule its own card and shows the number of active rules above the list. Click **Test rules** and enter sample text to see the result and replacement count without recording.
- **Vocabulary** shows whether the current model uses your terms, the prompt Whisper will receive and whether it fits. Open sync settings directly from Vocabulary or Replacements.
- **Text and paste** separates pasting, copying, text cleanup and editing. See when the whole queue will be copied, when Enter might send a message and which editing instructions go to the host PC. Prepare a preset in advance and try it on sample text.

#### Connection and preferences

- On the host, request an update check in a computer’s row or choose **Update multiple PCs**. Select individual PCs or all eligible ones. Follow each result from pending approval to the installed version or an error. Each PC keeps its own installation settings and sync permissions.
- On a connected PC, invitation discovery, direct connections, available models and dictionary sync each have their own section. Agents (MCP) groups permissions separately.
- **Preferences** groups widget, sound, privacy and application settings by task. Preview the widget glow as you choose it. Use Export and import to save settings with dictionaries or dictionaries alone to JSON and review changes before importing.

**Installation.** On Windows 10 or 11 x64, update from About or run `Whisperion-Setup.exe`. Updates keep your settings and pairings. For detailed LAN update progress, update both clients and run Setup on the host PC to update its network module. The installer has no Windows publisher signature, so SmartScreen may show a warning.

---

## Whisperion 2.4.0

### Русский

- [Скачать Whisperion для Windows](https://github.com/shitprovider/Whisperion-Desktop/releases/latest/download/Whisperion-Setup.exe)
- [История изменений](https://github.com/shitprovider/Whisperion-Desktop/blob/main/CHANGELOG.md)

- **Агенты по MCP (бета).** В разделе «Соединение → Агенты (MCP)» можно разрешить агенту предлагать замены, пополнять словарь и расшифровывать локальные аудио и видео целыми пакетами. Изменения словаря можно отменить. Доступ к файлам, смену и скачивание моделей вы разрешаете отдельно.
- **Видео в «Истории» (бета).** Перетащите файл в список записей, чтобы получить текст и прослушать звуковую дорожку. Доступен экспорт в TXT и JSON. Если модель вернула время реплик, можно сохранить субтитры SRT и VTT.
- Горячую клавишу можно убрать прямо в поле назначения. Пустые сочетания для повторной вставки и отмены записи теперь сохраняются после перезапуска. У каждого резервного микрофона появилась своя кнопка удаления. Значки корзины стали компактнее.

Для видео и пакетной обработки нужен встроенный сервер. Видео должно содержать одну звуковую дорожку. При первом импорте видео Whisperion скачает FFmpeg (около 37 МиБ). Прямой импорт по ссылке пока недоступен.

Windows 10 и 11 x64. Обновитесь через «О программе» или запустите `Whisperion-Setup.exe`. Настройки и сопряжение сохранятся. У установщика нет подписи издателя Windows, поэтому SmartScreen может показать предупреждение.

### English

- [Download Whisperion for Windows](https://github.com/shitprovider/Whisperion-Desktop/releases/latest/download/Whisperion-Setup.exe)
- [Changelog](https://github.com/shitprovider/Whisperion-Desktop/blob/main/CHANGELOG.md)

- **MCP agents (beta).** In Connection → Agents (MCP), let an agent suggest replacements, add vocabulary and transcribe batches of local audio and video files. You can undo dictionary changes. File access, model switching and model downloads have separate permissions.
- **Video in History (beta).** Drop a file onto the list to transcribe it and play back the audio. Export TXT or JSON, or save SRT and VTT subtitles when the model provides timestamps.
- Clear a shortcut directly in its field. Cleared shortcuts for pasting again and cancelling a recording now stay unassigned after restart. Each fallback microphone has its own remove button. Trash icons are more compact.

Video and batch transcription require the built-in server. Videos must have one audio track. Whisperion downloads FFmpeg (about 37 MiB) on the first video import. Direct URL import is not yet available.

On Windows 10 or 11 x64, update from About or run `Whisperion-Setup.exe`. Updates keep your settings and pairing. The installer has no Windows publisher signature, so SmartScreen may show a warning.

---

## Whisperion 2.3.4

### Русский

- [Скачать Whisperion для Windows](https://github.com/shitprovider/Whisperion-Desktop/releases/latest/download/Whisperion-Setup.exe)
- [История изменений](https://github.com/shitprovider/Whisperion-Desktop/blob/main/CHANGELOG.md)

- В «Тексте и вставке» на вкладке «Редактура» можно наследовать промпт основного ПК или отправлять свой. На каждом ПК можно хранить отдельные пресеты.
- В «Соединении» можно запросить обновление на одном, нескольких или всех подключённых ПК. Для этого включите сетевые обновления на обоих устройствах.
- При прокрутке замен и списка компьютеров кнопки добавления остаются на виду. Обновлены значки навигации и папок.

Для новых сетевых функций обновите оба ПК до 2.3.4. На старой версии первое обновление запустите через «О программе».

Windows 10 и 11 x64. Обновитесь через «О программе» или запустите `Whisperion-Setup.exe`. Настройки и сопряжение сохранятся. У установщика нет подписи издателя Windows, поэтому SmartScreen может показать предупреждение.

### English

- [Download Whisperion for Windows](https://github.com/shitprovider/Whisperion-Desktop/releases/latest/download/Whisperion-Setup.exe)
- [Changelog](https://github.com/shitprovider/Whisperion-Desktop/blob/main/CHANGELOG.md)

- In Text and paste → Editing, use the main PC’s prompt or send your own. Each PC can keep its own prompt presets.
- In Connection, request an update on one, several or all connected PCs. Enable network updates on both ends.
- Add buttons stay visible as you scroll through replacements and connected PCs. Navigation and folder icons have been refreshed.

The new network features require version 2.3.4 on both PCs. On older versions, start the first update from About.

On Windows 10 or 11 x64, update from About or run `Whisperion-Setup.exe`. Updates keep your settings and pairing. The installer has no Windows publisher signature, so SmartScreen may show a warning.

---

## Whisperion 2.3.2

### Русский

- [Скачать Whisperion для Windows](https://github.com/shitprovider/Whisperion-Desktop/releases/latest/download/Whisperion-Setup.exe)
- При первой встроенной установке по умолчанию выбран CPU. Мастер скачивает и проверяет GigaAM v4 Q8_0 (255 МБ) для русской речи. Если файл недоступен, установка продолжится. Выбрать другую модель можно в разделе «Модели».
- В новом профиле виджет запускается в виде капсулы с живым свечением. Панель раскрывается для показа результата пробной диктовки. При обновлении ваша форма виджета и свечение сохраняются.
- Папку данных достаточно выбрать при установке. Если прежняя история пуста, Whisperion сразу использует выбранную папку.
- Если найдены прежние диктовки, выберите «Скопировать историю» или «Продолжить без копирования». Оригиналы останутся на месте. Чтобы начать с пустой истории, выберите пустую папку при установке и продолжите без копирования.

#### Установка и совместимость

Windows 10 и 11 x64. Обновитесь через «О программе» или запустите `Whisperion-Setup.exe`. Настройки и сопряжение сохранятся.

#### Ограничения

Две истории не объединяются. Если в выбранной папке уже есть файл истории, Whisperion использует его. Отказ от копирования не сбрасывает настройки профиля. У EXE нет подписи издателя Windows, поэтому SmartScreen может показать предупреждение.

### English

- [Download Whisperion for Windows](https://github.com/shitprovider/Whisperion-Desktop/releases/latest/download/Whisperion-Setup.exe)
- A fresh built-in installation defaults to CPU. Setup downloads and verifies GigaAM v4 Q8_0 (255 MB) for Russian dictation. If the file is unavailable, setup continues. You can choose another model in Models.
- New profiles start with the compact widget and Voice reactive glow. The panel expands to show the trial result. Updates preserve your widget and glow preferences.
- Choose the data folder once during setup. If your previous history is empty, Whisperion uses the selected folder immediately.
- If Whisperion finds previous dictations, choose Copy history or Continue without copying. The originals stay in place. To start with an empty history, select an empty folder during setup and continue without copying.

#### Installation and compatibility

On Windows 10 or 11 x64, update from About or run `Whisperion-Setup.exe`. Updates keep your settings and pairing.

#### Known limitations

Whisperion cannot merge histories. If the selected folder already contains a history file, Whisperion uses it. Skipping the copy preserves your profile settings. The EXE has no Windows publisher signature, so SmartScreen may show a warning.

---

## Whisperion 2.3.1

### Русский

- [Скачать Whisperion для Windows](https://github.com/shitprovider/Whisperion-Desktop/releases/latest/download/Whisperion-Setup.exe)
- **Защита словаря и замен.** При первом подключении пустого профиля Whisperion скопирует в него существующие записи. Если при следующей синхронизации предстоит очистить список или удалить сразу несколько записей, обмен приостановится до подтверждения.
- На ПК, где могут исчезнуть записи, откройте «Соединение» → «Проверить удаление». Проверьте количество терминов и правил. «Нет» и закрытие окна сохраняют данные. «Да» разрешает только показанное изменение.

#### Установка и совместимость

Обновите оба ПК через «О программе» или запустите `Whisperion-Setup.exe` в Windows 10 или 11 x64. Настройки и сопряжение сохранятся. Для новой установки выберите модель или подключитесь к основному ПК. Горячая клавиша по умолчанию — Ctrl+Space.

#### Ограничения

Одиночное удаление из списка, в котором остаются другие записи, обычно передаётся автоматически. При разных версиях приложения удаление может ждать обновления второго ПК. Синхронизация по-прежнему доступна одной выбранной паре.

Мастер проверяет подпись манифеста и контрольную сумму архива. У EXE нет подписи издателя Windows, поэтому SmartScreen может показать предупреждение.

### English

- [Download Whisperion for Windows](https://github.com/shitprovider/Whisperion-Desktop/releases/latest/download/Whisperion-Setup.exe)
- **Vocabulary and replacement protection.** When you first connect an empty profile, Whisperion copies existing entries to it. If a later sync would clear either list or delete multiple entries at once, sync pauses for confirmation.
- On the PC that would lose entries, open Connection → Review deletion. Check the number of terms and rules. Choose No or close the dialog to keep your data. Yes approves only that change.

#### Installation and compatibility

Update both PCs from About or run `Whisperion-Setup.exe` on Windows 10 or 11 x64. Updates keep your settings and pairing. On a new installation, select a model or connect to the main PC. The default hotkey is Ctrl+Space.

#### Known limitations

Deleting one entry usually syncs automatically if other entries remain in the list. If the PCs run different versions, deletions may wait until both PCs are updated. Sync remains limited to one selected pair.

Setup verifies the manifest signature and archive checksum. The EXE has no Windows publisher signature, so SmartScreen may show a warning.

---

## Whisperion 2.3.0

### Русский

- [Скачать Whisperion для Windows](https://github.com/shitprovider/Whisperion-Desktop/releases/latest/download/Whisperion-Setup.exe)
- **Значок в «Пуске».** Мастер и встроенное обновление автоматически меняют старый значок стандартного ярлыка Whisperion. Откреплять приложение не нужно. Если вы назначили собственную иконку, она сохранится.
- **Диктовка и история.** Закрепите развёрнутый виджет, откройте историю и нажмите на строку, чтобы скопировать текст. Можно скопировать несколько записей подряд, сохранив очередь вставки.
- **Замены и словарь на двух ПК.** В разделе «Соединение» включите синхронизацию у выбранного компьютера и подтвердите её на втором. При первом подключении списки объединятся. Дальше изменения и удаления передаются после сохранения. Другие клиенты сервера к обмену не подключаются.
- **Выбор модели.** В каталоге можно сравнить варианты весов, посмотреть оценку расхода памяти и проверить скорость на своём ПК. Мастер установки показывает, какие движки нужны для выбранного устройства.

#### Установка и совместимость

Запустите `Whisperion-Setup.exe` в Windows 10 или 11 x64. При первой установке выберите модель в разделе «Модели» или подключитесь к другому ПК. Горячая клавиша по умолчанию — Ctrl+Space. Для обновления встроенного хоста завершите Whisperion через трей и укажите в мастере прежние папки приложения и данных. Обновление из программы меняет только клиент.

#### Ограничения

Для синхронизации установите эту версию на оба ПК. Обмен выключен по умолчанию и доступен одной паре. Передаются все термины и правила, включая отключённые. Выбрать отдельные строки пока нельзя. Сохраните локальные копии перед первым объединением, если хотите иметь возможность вернуться к прежним спискам.

Мастер проверяет подпись манифеста и контрольную сумму архива. У EXE нет подписи издателя Windows, поэтому SmartScreen может показать предупреждение.

### English

- [Download Whisperion for Windows](https://github.com/shitprovider/Whisperion-Desktop/releases/latest/download/Whisperion-Setup.exe)
- **Start menu icon.** Setup and in-app updates automatically refresh the default Whisperion shortcut icon. You can keep the app pinned. Custom icons are preserved.
- **Dictation and history.** Pin the expanded widget, open History and click a row to copy its text. You can copy several entries in a row without disturbing your paste queue.
- **Replacements and vocabulary on two PCs.** Under Connection, enable sync for one computer and confirm on the other. The first connection merges both lists. Subsequent edits and deletions sync when saved. Other clients on the same server stay outside the pair.
- **Model selection.** Compare weights, check estimated memory use and run a speed test on your PC. Setup shows which engines your selected device needs.

#### Installation and compatibility

Run `Whisperion-Setup.exe` on Windows 10 or 11 x64. On a new installation, choose a model under Models or connect to another PC. The default hotkey is Ctrl+Space. To update the built-in host, exit Whisperion from the tray and select your existing application and data folders in Setup. In-app updates replace only the client.

#### Limitations

Install this version on both PCs for sync. Sync is off by default and supports one pair. It shares all terms and rules, including disabled rules. You cannot select individual entries yet. Export a copy on each PC before merging if you want to keep the original lists.

Setup verifies the manifest signature and archive checksum. Windows SmartScreen may show a warning because the EXE has no publisher signature.

---

## Whisperion 2.2.2

### Русский

- Скачайте и запустите Whisperion-Setup.exe. Постоянная ссылка теперь ведёт на мастер последнего стабильного выпуска. Распаковывать ZIP вручную не нужно. Если у вас сохранился старый установщик, скачайте файл заново.
- В мастере можно выбрать язык и устройство. Значки «?» поясняют настройки. При загрузке видны название компонента, шкала и проценты. Отменить загрузку можно кнопкой, крестиком или клавишей Esc.
- При чистой установке модель не скачивается. Для встроенного режима на NVIDIA может потребоваться около 736 МБ для движка CUDA. Модель выберите в разделе «Модели» после установки.

#### Установка и совместимость

Windows 10/11 x64. Для обновления встроенного хоста завершите Whisperion через трей и укажите прежние папки приложения и данных. Обновление из программы заменяет только клиент. Мастер проверяет подпись выпуска и контрольную сумму пакета.

#### Ограничения

Отмена недоступна на этапе итоговой записи файлов. У EXE нет подписи издателя Windows, поэтому SmartScreen может показать предупреждение.

### English

- Download and run Whisperion-Setup.exe. The permanent link now delivers the wizard from the latest stable release. No manual extraction is required. Download a fresh copy if you have an older installer.
- Choose your language and device in the wizard. Question marks explain the settings. Downloads show the component, a progress bar and a percentage. Use Cancel, the close button or Esc to stop a download.
- Clean installs do not download a model. The built-in NVIDIA CUDA engine may require a download of about 736 MB. Choose a model under Models after installation.

#### Installation and compatibility

Windows 10/11 x64. To update the built-in host, exit Whisperion from the tray and select the existing application and data folders. In-app updates replace only the client. The wizard checks the release signature and package checksum.

#### Limitations

Cancellation is unavailable during the final file commit. Windows SmartScreen may display a warning because the EXE has no publisher signature.

---

## Whisperion 2.2.1

### Русский

- В «Текст и вставка → Редактура» появились редактируемые пресеты системного промпта. Можно исправить опечатки, убрать оговорки, структурировать заметку или переписать текст. Плюс создаёт именованную копию. Правки сохраняются автоматически, а круговая стрелка восстанавливает исходную инструкцию выбранного встроенного пресета.
- «Настройки → Экспорт и импорт» переносит горячие клавиши, словари, правила замены и пресеты в JSON. На чистом профиле восстановление включает словари. Для своего словаря можно выбрать объединение или замену в предварительном просмотре.
- В мастере установки кнопки «?» поясняют режим работы, папку данных, выбор устройства, выгрузку модели, адрес сервера и контекст Docker. Мастер поддерживает русский и английский языки. При чистой установке модель не скачивается.
- В «Диктовка → Горячие клавиши» один список задаёт режим записи по нажатию, при удержании или автоматически. Добавлена обработка экранной клавиатуры. Существующие сочетания сохраняются, по умолчанию используется Ctrl+Пробел.
- Фоновая проверка обновлений выполняется при запуске и затем раз в сутки. Предложение откладывается до паузы после диктовки. Можно проверить обновления вручную в «О программе» или получать подписанные пакеты через сопряжённый ПК.

#### Установка и совместимость

Для нового мастера скачайте ZIP для Windows 10/11 x64, распакуйте целиком и запустите **Install-Whisperion.exe**. Постоянный онлайн-установщик сохраняет прежний интерфейс и проверяет подпись выпуска. Для обновления встроенного хоста завершите Whisperion через трей и установите в прежние папки. Обновление из программы заменяет только клиент.

Перед чистой установкой экспортируйте настройки за пределы папок приложения и данных. В версиях 2.1.1 и 2.2.0 экспорт находится в «Настройки → Приложение». Модели, история и ключи сопряжения в файл не входят. После полного удаления профиля заново подключите ПК через «Связь».

#### Ограничения

Промпт можно менять у моделей со свободной инструкцией. При редактуре через основной ПК настройте его там. Встроенный режим поддерживает совместимые Radeon через Vulkan. Для Docker доступны CPU и NVIDIA CUDA. Проверка на физических RX 9070 XT и встроенных Intel ещё не проводилась. Отмена недоступна на этапе итоговой записи файлов. У EXE нет подписи издателя Windows, поэтому SmartScreen может показать предупреждение.

### English

- In Text and paste → Editing, edit the system prompt for each preset. Correct typos, clean up speech, structure notes or rewrite text. Use + to create a named copy. Edits are saved automatically. Reset restores the selected built-in prompt.
- Preferences → Export and import transfers hotkeys, dictionaries, replacements and prompt presets as JSON. A fresh profile restores dictionaries by default. Preview changes and choose whether to merge or replace existing entries.
- The setup wizard now explains deployment, storage, devices, idle unloading, server addresses and Docker contexts. Choose English or Russian during setup. Fresh installs leave model downloads to you.
- Dictation → Hotkeys now has a single selector for toggle, hold and automatic recording. Added on-screen keyboard handling. Existing shortcuts are preserved. The default is Ctrl+Space.
- Check for updates at startup and once a day. Update prompts wait for a pause after dictation. Check manually in About or receive signed updates from a paired PC.

#### Installation and compatibility

For the new wizard, download the Windows 10/11 x64 ZIP, extract everything and run **Install-Whisperion.exe**. The permanent online installer keeps its original interface and verifies the signed release. To upgrade the built-in host, exit Whisperion from the tray and install to the existing folders. In-app updates replace only the client.

Before a clean install, export settings outside the application and data folders. In 2.1.1 and 2.2.0, use Preferences → Application. The export excludes model files, history and pairing keys. After removing the entire profile, pair the computers again in Connection.

#### Limitations

Models with fixed instructions cannot use prompt presets. Configure a shared editor on the host PC. Built-in mode supports compatible Radeon devices via Vulkan. Docker supports CPU and NVIDIA CUDA. Physical RX 9070 XT and Intel integrated graphics remain untested. Cancellation is unavailable during the final file commit. Windows SmartScreen may warn because the executables have no publisher signature.

---

## Whisperion 2.2.0

### Русский

- Во встроенном режиме можно выбрать CPU, NVIDIA с CUDA или видеокарту с Vulkan, включая совместимую встроенную графику AMD и Intel. Если видеокарт несколько, выберите нужную на ПК с моделями. «Тест скорости» сравнивает устройства на одной фразе.
- Whisper и совместимые модели GGUF используют один каталог. Для GGUF на видеокарте нужен Vulkan, в том числе на NVIDIA. Каталог учитывает возможности выбранного устройства.
- При чистой установке веса больше не скачиваются автоматически. Выберите модель в разделе «Модели». Новый сервер Docker с пустым томом тоже ждёт команды загрузки.
- Новый мастер позволяет выбрать русский или английский язык. Во время загрузки видны компонент, шкала и проценты. Отменить загрузку можно кнопкой, крестиком или Esc. При закрытии мастера завершаются и его загрузчики.
- Можно выгрузить последнюю модель распознавания или постобработки, снять выбор галочкой и удалить файл после подтверждения. Внешний файл редактора при отключении сохраняется.
- Средняя и боковые кнопки мыши назначаются одним нажатием. Горячая клавиша сохраняется при отпускании основной клавиши, даже если раньше отпустить Ctrl.

#### Установка и совместимость

Для нового мастера скачайте ZIP для Windows 10/11 x64, распакуйте целиком и запустите **Install-Whisperion.exe**. Мастер проверяет файлы распакованного пакета. Постоянный онлайн-установщик сохраняет прежний интерфейс и проверяет подпись выпуска.

На ПК с моделями завершите Whisperion через трей и установите в прежние папки, чтобы обновить хост. На других ПК достаточно обновления клиента через «О программе». Для подключения по сети проверьте «Связь» → «Доступ с другого ПК» на основном ПК. Сочетание по умолчанию — Ctrl+Пробел.

#### Ограничения

Нужны совместимый драйвер и достаточно памяти. При нехватке памяти выберите меньшую модель или CPU. На Radeon RX 9070 XT и встроенной графике Intel проверка на реальных устройствах ещё не проводилась. Docker поддерживает CPU и NVIDIA CUDA. Во время итоговой записи файлов отмена недоступна. У EXE нет подписи издателя Windows, поэтому SmartScreen может показать предупреждение.

### English

- In built-in mode, choose CPU, NVIDIA CUDA or a Vulkan GPU, including supported AMD and Intel integrated graphics. Switch between multiple GPUs on the PC hosting the models. Speed test compares devices using the same recording.
- The catalog filters Whisper and supported GGUF models by device capabilities. GPU inference for GGUF requires Vulkan, including on NVIDIA.
- Fresh installations no longer download speech weights automatically. Choose a model in Models. A new Docker server with an empty volume also waits for an explicit load.
- The new wizard lets you choose English or Russian and shows the current component and its download percentage. Cancel with the button, the close control or Esc. Downloader processes exit with the wizard.
- Unload, deselect and remove even the last speech model or text editor model. Disconnecting an external editor file keeps the original.
- Middle and side mouse buttons now register with one click. Shortcuts are saved when you release the main key, even if you release Ctrl first.

#### Installation and compatibility

For the new wizard, download the Windows 10/11 x64 ZIP, extract everything and run **Install-Whisperion.exe**. It checks the extracted package files. The permanent online installer keeps its previous interface and verifies the release signature.

On the model PC, exit Whisperion from the tray and install into the existing folders to update the host. On other PCs, update the client from About. Check LAN sharing under Connection on the main PC. The default shortcut is Ctrl+Space.

#### Limitations

GPU support depends on the driver and available memory. Try a smaller model or CPU if necessary. Radeon RX 9070 XT and Intel integrated graphics have yet to be tested on physical devices. Docker supports CPU and NVIDIA CUDA. Cancellation is unavailable while committing the final files. Windows may show a SmartScreen warning because the executables have no publisher signature.

---

## Whisperion 2.1.1

### Русский

- Несколько ПК могут диктовать одновременно. Пока встроенный редактор обрабатывает один текст, распознавание принимает запись другого пользователя. Следующий текст дожидается своей очереди.
- Запросы одного ПК идут по порядку. Между разными ПК очередь чередуется. При отключении или отзыве доступа ожидающие запросы снимаются. Запоздалый ответ не попадёт другому пользователю.

#### Установка и совместимость

На основном ПК закройте Whisperion в трее и запустите установщик для Windows 10/11 x64. Укажите прежние папки. Для очередей нужен сетевой модуль 2.1.1. На остальных ПК достаточно обновления через «О программе». Сопряжённые клиенты 2.1.0 совместимы.

У распознавания и редактуры отдельные очереди по восемь мест, до двух на одно разрешение в каждой. Старый общий ключ даёт один лимит на всех. При перегрузке повторите запрос позже. Сетевой модуль не сохраняет очередь после перезапуска.

Установщик проверяет подпись выпуска. У EXE нет подписи издателя Windows, поэтому SmartScreen может показать предупреждение.

### English

- Several PCs can dictate at once. While the built-in editor processes one text, speech recognition can accept another user's recording. The next text waits for its turn.
- Requests from one PC stay in order. Separate PCs take turns. Disconnecting or revoking access removes pending work. A late reply cannot reach another user.

#### Installation and compatibility

On the host PC, exit Whisperion from the tray and run Setup for Windows 10/11 x64. Keep the existing folders. Queues require LAN module 2.1.1. Other PCs can update from About. Paired 2.1.0 clients remain compatible.

Speech recognition and editing each have eight slots, with up to two per pairing in each queue. PCs using a legacy shared key share one limit. If a queue is full, retry later. Restarting the LAN module clears the queues.

Setup verifies the signed release manifest. Windows may show a SmartScreen warning because the EXEs lack a Windows publisher signature.

---

## Whisperion 2.1.0

### Русский

- Сопряжение с основным ПК теперь даёт доступ и к его встроенному редактору. На втором ПК автоматически выбирается «На ПК распознавания». Внешний API подключается отдельно, его настройки сохраняются.
- При первом запуске можно проверить диктовку без вставки в документ. В новом профиле запись запускается по Ctrl+Space. Прежние назначения клавиш сохраняются.
- Развёрнутый виджет показывает горячую клавишу и итоговый текст. Галочка отмечает успешную постобработку. Даже длинную фразу можно скопировать целиком.
- Фразы из очереди можно вставить по порядку одним действием и выбрать разделитель между ними.

#### Установка и совместимость

Скачать Whisperion для Windows 10/11 x64

На основном ПК запустите установщик и укажите прежние папки, чтобы обновить сетевой модуль. Включите встроенный редактор. На втором ПК достаточно обновить приложение через «О программе». С прежним сетевым модулем распознавание продолжит работать без общей редактуры.

Модели загружаются отдельно. Установщик проверяет подпись выпуска. У EXE нет подписи издателя Windows, поэтому SmartScreen может показать предупреждение.

### English

- Pair once to use both speech recognition and the built-in editor on the host PC. Clients select “On the recognition PC” automatically. External API settings remain available separately.
- Try dictation on first launch without pasting into a document. New profiles use Ctrl+Space. Existing shortcuts are preserved.
- The expanded widget shows the shortcut and final text. A check mark indicates successful editing. Copy the full text even when the preview is shorter.
- Paste queued phrases in order with one action and choose the separator.

#### Installation and compatibility

Download Whisperion for Windows 10/11 x64

On the host PC, run Setup with the existing folders to update the LAN module and enable the built-in editor. On the second PC, update from About. Older LAN modules still support dictation without shared editing.

Models download separately. Setup verifies the signed release manifest. Windows may show a SmartScreen warning because the EXEs lack a Windows publisher signature.

---

## Whisperion 2.0.0

### Русский

- В «Моделях» можно выбрать Whisper, Parakeet, Qwen3-ASR или GigaAM. Для Whisper появился тест скорости на CPU и видеокарте. Адрес сервера и доступ с других ПК переехали в «Связь».
- Распознанный текст можно отредактировать локальной языковой моделью. В истории можно открыть аудиофайл и сравнить два результата распознавания без вставки в документ.
- Постоянный установщик скачивает последнюю стабильную версию. В режиме «Только клиент» установка обходится без PowerShell. Встроенное обновление доступно без входа в GitHub. На сопряжённом ПК можно включить установку стабильных обновлений при простое.

#### Установка и совместимость

Windows 10/11 x64. Для перехода с 1.x закройте Whisperion в трее и запустите установщик. Укажите прежние папки приложения и данных. Для установки без скачивания пакета выберите полный Setup 2.0.0. Движок и модели загружаются отдельно.

Встроенное обновление заменяет только клиент. Для новых моделей на основном ПК обновите хост через Setup. Автоматическая установка по сети по умолчанию выключена. Манифест выпуска подписан ключом проекта. У EXE нет подписи издателя Windows, поэтому SmartScreen может показать предупреждение.

### English

- Choose Whisper, Parakeet, Qwen3-ASR or GigaAM in Models. Compare CPU and GPU speed for Whisper. Server addresses and LAN sharing are now in Connection.
- Edit transcripts with a local language model. Open an audio file in History and compare two transcripts without pasting either one.
- The online installer downloads the latest stable build. Client-only setup no longer needs PowerShell. In-app updates require no GitHub account. Paired PCs can opt into automatic installation of stable updates when idle.

#### Installation and compatibility

Windows 10/11 x64. To upgrade from 1.x, exit Whisperion from the tray, run Setup and keep your existing app and data folders. The full 2.0.0 installer includes the app package. Engines and models are separate downloads.

In-app updates replace the client only. Use Setup on the host PC for the new model families. Automatic LAN installation is off by default. The project signs the release manifest. Windows may show a SmartScreen warning because the EXEs lack a Windows publisher signature.
