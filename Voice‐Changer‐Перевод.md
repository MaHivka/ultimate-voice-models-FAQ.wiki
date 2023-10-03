# Voice-Changer-Перевод

Voice-Changer-Перевод - это перевод [руководства](https://github.com/RavenCutie21/Voice-Changer-Settings#tldr-there-are-no-perfect-settings) от [RavenCutie21](https://github.com/RavenCutie21). Данное руководство содержит очень большое кол-во информации, которая может помочь вам с работой и настройкой Voice-changer'а, читайте его хорошо, чтобы ответить на большинство ваших вопросов, которые не связанны с ошибками.

Большое спасибо [Raven](https://discord.com/users/824922747423031359) (Discord: @ravencutie21) за предоставление разрешения на перевод и распространение перевода!
<br><br>


## Руководство по [Voice-changer](https://github.com/w-okada/voice-changer/) от [W-Okada](https://github.com/w-okada)

Данное руководство написано: [Raven](https://discord.com/users/824922747423031359)  
Если вы редактируете эту статью, укажите здесь свои авторские права: [Copyrights](https://github.com/MaHivka/ultimate-voice-models-FAQ/wiki/Copyrights)

<br>
<b> Данное руководство написано для Discord сервера <a href="https://discord.gg/aihub">AI Hub</a> </b>
<br><br><br>

[FAQ по W-Okada](https://rentry.co/W-Okada-FAQ) - Официальный FAQ, но в нем мало информации

<br>


## Другие ссылки

* [Локальные исправления ошибок от Antasma](https://docs.google.com/document/d/e/2PACX-1vQIwJ3MVidhgEaXwWFl0xpVonVOVfneaNVADd7-NMWFgPIsfWWhG8NNqzQMsXDIOGlBIfxscoIm2_6I/pub)
* [Гайд на Colab от Antasma](https://docs.google.com/document/d/e/2PACX-1vTIceEcBfS6Zqolv_QEysrFfI_EJikPxozWptP_EjkpLVl-l-gdo-ijBonQMTviAHEYm5emmd9k9TdC/pub)
* [Полезные ссылки от Sushi](https://linktr.ee/sushi2022)
<br>


## Быстрая установка

* NVIDIA / CPU - [Version 14 gpu-cuda](https://huggingface.co/wok000/vcclient000/resolve/main/MMVCServerSIO_win_onnxgpu-cuda_v.1.5.3.14.zip) или [Version 13 gpu-cuda](https://huggingface.co/wok000/vcclient000/blob/main/MMVCServerSIO_win_onnxgpu-cuda_v.1.5.3.13.zip)
* AMD / INTEL ARC - [Version 14 directml](https://huggingface.co/wok000/vcclient000/resolve/main/MMVCServerSIO_win_onnxdirectML-cuda_v.1.5.3.14.zip) или [Version 13 directml](https://huggingface.co/wok000/vcclient000/blob/main/MMVCServerSIO_win_onnxdirectML-cuda_v.1.5.3.13.zip)
* MAC (MAC на основе Intel НЕ РАБОТАЮТ!) - [Version 14 Mac](https://huggingface.co/wok000/vcclient000/resolve/main/MMVCServerSIO_mac_onnxcpu-nocuda_v.1.5.3.14.zip) or [Version 13 Mac](https://huggingface.co/wok000/vcclient000/blob/main/MMVCServerSIO_mac_onnxcpu-nocuda_v.1.5.3.13.zip)
* [Новая ссылка на Colab](https://colab.research.google.com/github/hinabl/voice-changer-colab/blob/master/Hina_Modified_Realtime_Voice_Changer_on_Colab.ipynb)
<br>


## Виртуальные кабели


### Windows

* [VAC (Virtual-Audio-Cable от Muzychenko)](https://software.muzychenko.net/freeware/vac470lite.zip) - этот виртуальный кабель на входе и выходе называется Line 1
* [VB Audio Virtual Cable](https://vb-audio.com/Cable/) - этот виртуальный кабель является озвученным, вход называется VB Cable Output, а выход - Input.


### MAC

* [Blackhole Virtual Audio Cable](https://existential.audio/blackhole/)
* [Voicemeeter](https://vb-audio.com/Cable/)
<br>


## Настройки

После прочтения этого оглавления подстраивайте все под себя.
<br><br>


### Известные настройки под большинство видеокарт

⚠ Если то, что указано в списке, не дает четкого звука, перейдите к следующему по величине значению chunk, например: 96 ➡️ 112 ➡️ 128 и т.д.
<br><br>


#### AMD

**⚠ Если у вас 8гб+ VRAM, то ставьте RMVPE_ONNX, иначе CREPE\_TINY**

| Серия видеокарт | CHUNK | EXTRA | ONNX               |
| --------------- | ----- | ----- | ------------------ |
| 560             | 256+  | 8192  | :white_check_mark: |
| 570             | 192+  | 8192  | :white_check_mark: |
| 580             | 192+  | 8192  | :white_check_mark: |
| 5xxx XT         | 192+  | 8192  | :white_check_mark: |
| 6xxx XT         | 128+  | 16384 | :white_check_mark: |
| 7xxx XT         | 112+  | 16384 | :white_check_mark: |

> Варианты, не относящиеся к XT, либо такие же, либо на 1 чанк больше  
> XTX должен быть таким же или на 1 значение чанка меньше
<br>


#### NVIDIA

**⚠ Если у вас 8гб+ VRAM, то ставьте RMVPE, иначе CREPE\_TINY**

| Серия карт | CHUNK | EXTRA | ONNX |
|----------- | ----- | ----- | ---- |
| 40xx       | 80+   | 16384 | :x:  |
| 30xx       | 96+   | 16384 | :x:  |
| 20xx       | 112+  | 8192  | :x:  |
| 16xx       | 128+  | 8192  | :x:  |
| 10xx       | 128+  | 8192  | :x:  |

**⚠ Для видеокарт NVIDIA с 4гб VRAM**
* CHUNK: 192+
* EXTRA: 8192
<br>

**⚠ Карты для ноутбуков относятся к предыдущему поколению, например, если у вас ноутбук 30-й серии,<br>⚠ то используйте 20-ю серию в качестве ориентира в таблице выше**
<br><br><br>


### Мои настройки на RTX 3070 следующие: 

* `F0 Det`: rmvpe
* `CHUNK`: 96
* `EXTRA`: 16384

<br>

**Внимание!** Автор говорит о своих настройках, поэтому у вас они могут не работать!
<br><br>


### Общие настройки

* Используйте клиентский режим, единственным преимуществом серверного режима является немного меньшая задержка, но клиентский режим значительно проще в настройке.
<br><br>

Краткое объяснение в фиктивных терминах + быстрая ссылка на расширенные настройки:
* Первый вариант / Второй вариант
* Самый низкий - Самый высокий
<br>


#### Одинаково для всех

Описание настроек и их значений, которые будут подходить в большинстве случаев!


##### TUNE

он же высота тона или просто тюн:
> МУЖСКОЙ К МУЖСКОМУ / ЖЕНСКИЙ К ЖЕНСКОМУ -3 - +3 - типичный диапазон  
> От женского к мужскому - от -6 до -12 - типичный диапазон  
> От мужчины к женщине от +6 до +12 - типичный диапазон


##### INDEX

Index - это вспомогательный файл для модели, который используется ТОЛЬКО для каверов:
* Установите его значение в 0, чтобы решить проблему с повышенным потреблением ресурсов.


##### GAIN 

Вам не нужно трогать усиление, но попробуйте добиться того, чтобы ваш обычный микрофон в OBS был в диапазоне от -25 дБ до -12 дБ при нормальном разговоре, если это не так, то немного поднимите усиление в устройстве изменения голоса. Вам не нужно поднимать его до конца. Если это так, и даже после подавления шума вы все равно немного шумите, сделайте 0.7, 1.4output, чтобы вернуть нормальный уровень громкости.


##### SSD/NVME

Если вы хотите установить Voice-changer на SSD или NVME-накопитель и у вас хороший процессор, а видеокарта имеет не менее 8Гб видеопамяти, то вы сможете использовать Voice-changer в играх. <!-- так я понял содержание этой хрени, но скорее всего неправильно -->


##### SYMLINK

Если вы хотите разместить Voice-changer на другом диске, то используйте SYMLINK и поместите ее на диск C, чтобы не допустить появления ошибок.
<br><br>


#### Некоторые настройки для видеокарт/процессоров


##### NVIDIA

* `F0 Det`: RMVPE/CREPE_TINY
* `CHUNK`: 112
* `EXTRA`: 4096-16384
* Тип модели: ЛЮБОЙ (SVC/RVC и прочие)
<img src="https://raw.githubusercontent.com/RavenCutie21/Voice-Changer-Settings/main/Quick%20Settings%20Images/Nvidia%20Settings.png">
<br>


##### AMD/INTEL

* `F0 Det`: RMVPE_ONNX/CREPE_TINY
* `CHUNK`: 112
* `EXTRA`: 4096-16384
* Тип модели: ONNX (обязательный экспорт перед использованием)
<img src="https://raw.githubusercontent.com/RavenCutie21/Voice-Changer-Settings/main/Quick%20Settings%20Images/AMD_ARC_Settings.png">
<br>


##### CPU

* `F0 Det`: Dio/Harvest
* `CHUNK`: 448
* `EXTRA`: 4096-16384
* Тип модели: ONNX (обязательный экспорт перед использованием)
<img src="https://raw.githubusercontent.com/RavenCutie21/Voice-Changer-Settings/main/Quick%20Settings%20Images/reCPU%20settings.png">
<br><br>


## Доп. информация

<br>

Дата последнего обновления: 01.10.2023 (ДД.ММ.ГГГГ)<br>
Повторюсь, но все же, огромное спасибо [Raven](https://discord.com/users/824922747423031359) (Discord: @ravencutie21) за предоставление разрешения на перевод и распространение перевода!

<br><br>