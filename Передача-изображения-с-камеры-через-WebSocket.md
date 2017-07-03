### Постановка задачи
Необходимо передать изображение с камеры некоторой робототехнической платформы клиенту, который подключен к той же WiFi-сети, что и платформа.
### Инструментарий
Python, OpenCV, Асинхронный веб-сервер Tornado, JavaScript
### Ссылка на репозиторий с примером
https://github.com/AntonioMichaelAlvarez/BotRemoteControl
### Описание алгоритма
На стороне платформы стартует веб-сервер, который может обрабатывать запросы веб-клиентов. Помимо обработки входящих запросов он также открывает камеру для получения видеопотока. В цикле сервер захватывает кадр с камеры и преобразовывает его в кадр в формате JPEG:
```python
def frame_loop(self):
    global ws_handler
    while self.is_running:
        res, self.frame = self.cap.read()
        cv2.waitKey(1)
        if ws_handler != None:
            # Encode image data to JPEG
            ws_handler.put_img(cv2.imencode(".jpg", self.frame)[1].tostring())
```
Здесь `ws_handler` — ссылка на объект класса `WebSocketHandler`, который в Tornado исполняет роль WebSocket-сервера. Полученный кадр посылается всем клиентам, которые подключены в данный момент по протоколу WebSocket:
```python
def put_img(self, imgdata):
    for client in self.clients:
        client.write_message(imgdata, binary=True)
```
На данном этапе клиентам посылается преобразованный в массив байтов Numpy-массив, содержащий информацию об изображении в формате JPEG. Клиенту остаётся преобразовать полученный набор байтов в изображение. В JavaScript это достигается использованием метода `URL.createObjectURL(data)`:
```javascript
aw.onupdate(function(evt){
    var ta = document.querySelector("#videocontrol");
    // Set image element's source to Blob data
    ta.src = URL.createObjectURL(evt.data);
});
```
Здесь `aw` — объект-обёртка над объектом типа WebSocket. Обработчик `onupdate` вызывается по событию получения нового сообщения через WebSocket. Полученные данные преобразовываются в изображение в браузере.
