# Voice-Changer
[Voice-Changer (от w-okada)](https://github.com/w-okada/voice-changer) - это ИИ для изменения голоса в реальном времени.
<br><br>


## Установка

### Минимальные требования:

* Видеокарта: GTX 1050 ti / эквивалент от AMD и выше (не менее 3-х гб видеопамяти)
* Оперативная память: 8 Гб (желательно с файлом подкачки)
* Место на диске: 8 Гб (возможно и меньше)
<br>


### Процесс установки

1. Установите версию программы под вашу видеокарту и процессор:
   * [Для Nvidia](https://huggingface.co/wok000/vcclient000/resolve/main/MMVCServerSIO_win_onnxgpu-cuda_v.1.5.3.15.zip?download=true) (если у вас древний процессор)
   * [Для Nvidia](https://huggingface.co/wok000/vcclient000/resolve/main/MMVCServerSIO_win_onnxgpu-cuda_v.1.5.3.17b.zip?download=true) (если у вас хороший процессор)
   * [Для AMD/Intel](https://huggingface.co/wok000/vcclient000/resolve/main/MMVCServerSIO_win_onnxdirectML-cuda_v.1.5.3.15.zip?download=true) (если у вас древний процессор)
   * [Для AMD/Intel](https://huggingface.co/wok000/vcclient000/resolve/main/MMVCServerSIO_win_onnxdirectML-cuda_v.1.5.3.17b.zip?download=true) (если у вас хороший процессор)
<br>


### Виртуальные кабели


#### Windows

* [VAC (Virtual-Audio-Cable от Muzychenko)](https://software.muzychenko.net/freeware/vac470lite.zip) - этот виртуальный кабель на входе и выходе называется Line 1
<br>


#### MAC

* [Blackhole Virtual Audio Cable](https://existential.audio/blackhole/)
* [Voicemeeter](https://vb-audio.com/Cable/)
<br>


## Настройки


### Показатели:
* `vol` - громкость
* `buf` - ?
* `res` - задержка, появляется в результате сложения CHUNK и EXTRA?


### Основные настройки:
* `GAIN IN` - входящая громкость вашего микрофона
* `GAIN OUT` - выходящая громкость уже измененного голоса
* `TUNE` - тон, его вы должны подобрать под модель
* `INDEX` - Показатель индекса, проще говоря, index - это вспомогательный файл для модели, который может изменять качество звука
* `F0 Det.` - Алгоритм извлечения высоты, выбирать под железо (хорошее железо - rmvpe, плохое - harvest/crepe_tiny)
* `Echo` - Подавление эха
* `Sup1` и `Sup2` - Подавление шума
* `S.Thresh` - Нойз гейт
* `CHUNK` - Чем больше значение, тем лучше преобразование, но больше задержка
* `EXTRA` - Чем больше значение, тем лучше точность преобразования, но больше задержка
* `GPU` - Видеокарта

Краткое описание: вы должны максимально сильно уменьшить CHUNK и EXTRA, чтобы получить качественный звук с минимальной задержкой


### Универсальные настройки (честно, не знаю насколько)

Если в столбце ONNX вы видите ✅, то в первую очередь вы должны экспортировать модель в ONNX!

#### NVIDIA

| Видеокарта | F0 Det | CHUNK | EXTRA | ONNX  |
| ---------- | ------ | ----- | ----- | ----- |
| GTX 750Ti  | crepe  | 320   | 4096  | :x:   |
| GTX 1050   | crepe  | 320   | 4096  | :x:   |
| GTX 1660S  | rmvpe  | 192   | 8-16k | :x:   |
| RTX 2060S  | rmvpe  | 192   | 8-16k | :x:   |
| RTX 3060   | rmvpe  | 192   | 8-16k | :x:   |
| RTX 4060   | rmvpe  | 192   | 8-16k | :x:   |
<br>


#### Colab
| Видеокарта | F0 Det      | CHUNK | EXTRA | ONNX  |
| ---------- | ----------- | ----- | ----- | ----- |
| T4         | rmvpe_onnx  | 96    | 16384 | :x:   |
<br>


#### AMD

| Видеокарта  | F0 Det      | CHUNK | EXTRA | ONNX               |
| ----------- | ----------- | ----- | ----- | ------------------ |
| Vega 8      | rmvpe_onnx  | 256  | 4-8k   | :white_check_mark: |
| RX 480      | rmvpe_onnx  | 192  | 8-16k  | :white_check_mark: |
| RX 580-6600 | rmvpe_onnx  | 192   | 8-16k | :white_check_mark: |
<br>


#### Mac

| Устройство     | F0 Det                   | CHUNK | EXTRA | ONNX               |
| -------------- | ------------------------ | ----- | ----- | ------------------ |
| MacBook Pro M1 | rmvpe\_onnx/crepe\_tiny  | 192   | 8-16k | :white_check_mark: |
| MacBock Pro M2 | rmvpe\_onnx/crepe\_tiny  | 192   | 8-16k | :white_check_mark: |

<br>
 
## Доп. информация

<br>
Дата последнего изменения: 11.02.2024 (ДД.ММ.ГГГГ)<br>
Специальное спасибо Электроебану за предоставленную информацию
<br><br>