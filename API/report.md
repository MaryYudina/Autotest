# Part1. News API
Для начала получаем API KEY зарегистрировавшись на сайте https://newsapi.org 
Сохранеям API KE, он нам понадобится для выполнения запросов

**API-ключ** – это уникальная строка символов, которая используется для аутентификации и авторизации при взаимодействии с API (интерфейсом программирования приложений). Он служит для идентификации и подтверждения того, что приложение или пользователь имеет право использовать определенные ресурсы или функциональность API
(bd4ca57f71b54ff280a50ae6389c2819)

+ Создали новую коллекцию в postman 
![Создание коллекции в Postman](./pictures/part1_1.png)
+ Сохранили наш сгенерированный api key во вкладке Autharization и выбрали тип Bearer Token 
![Сохранение api key](./pictures/part1_11.png)

1. Необходимо получить все новости по теме linux

**Newsapi.org** - это популярный сервис, представлюящий API для доступа к новостным статьям из 
тысячи источников по всему миру. Он позволяет искать новости по ключевым словам, категориям, языку, дате и 
другим параметрам.
query-параметры: это дополнительные параметры в части URL. Они начинаются после ? и разделяются & 
В нашем первом запросе у нас один параметр q=linux

- GET  [https://newsapi.org/v2/everything?q=linux](https://newsapi.org/v2/everything?q=linux)
![1](./pictures/part1_2.png)


2. Получить все новости по теме «Разработка» на русском языке за последние 15 дней

Параметры:
 - hl (host language/human language)
 - from/to

 ![2](./pictures/part1_3.png)

 - GET  [https://newsapi.org/v2/everything?q=разработка&hl=ru&from=2025.06.14&to=2025.06.29](https://newsapi.org/v2/everything?q=разработка&hl=ru&from=2025.06.14&to=2025.06.29)



3. Получить все новости по теме linux на русском языке на 3 странице, на каждой из которых по 10 новостей

Параметры: 
 - page=N (параметр пагинации)
 - per_page=N(коли-во элементов на странице)

 ![3](./pictures/part1_4.png)

 - GET [https://newsapi.org/v2/everything?q=linux&hl=ru&page=3&per_page=10](https://newsapi.org/v2/everything?q=linux&hl=ru&page=3&per_page=10)



4. Получить все заголовки новостей для страны Россия по теме «наука» (science)
Параметры: 
 - country=RU

  ![4](./pictures/part1_5.png)

 - GET [https://newsapi.org/v2/top-headlines?category=science&country=ru](https://newsapi.org/v2/top-headlines?category=science&country=ru)


**Эндпоинты (или маршруты)** — это адреса в веб-приложениях или API, по которым можно получить доступ к определенным данным или функциям. Простыми словами, это "точки входа" для взаимодействия с сервером.
Пример:

Представьте, что API — это ресторан, а эндпоинты — это меню. Каждый пункт в меню (эндпоинт) предлагает что-то конкретное:

    /top-headlines Это как заказ "самых свежих новостей". Когда вы обращаетесь к этому эндпоинту, вы получаете актуальные заголовки новостей.
    /everything: Это как заказ "всех новостей по теме". Вы можете указать, о чем хотите узнать, и получите все новости по этой теме


# Part2. Инструменты разработчика

Ссылка на вакансию Тестировщик (QA) в компанию ООО "ЭЛТЭКС". Перешла в нее под своим аккаунтом на hh, чтобы открыть контакты компании, но при отправлке запроса через Postman вышла ошибка 403
 - GET [https://novosibirsk.hh.ru/vacancy/122145672/contacts?employerId=828199](https://novosibirsk.hh.ru/vacancy/122145672/contacts?employerId=828199)

    ![6](./pictures/part2_6.png)

    ![7](./pictures/part2_7.png)

    ![8](./pictures/part2_8.png)


    Таким образом, получить данные контактов не представляется возможным 
    из-за особенностпей работы API сайта hh.ru. Увидеть сами контакты можно с помощью интерфейса сайта hh.ru


    # Part3. Телеграм-бот

1. Создай своего бота. Это делается абсолютно бесплатно через BotFather. Не забудь сохранить токен!
    
     Телеграм бот был использован с проекта CI/CD

      **Токен:** 7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU 

2. Изучи, в каком формате посылаются запросы к боту через api.telegram.org

  **Bot API** — HTTP-интерфейс, созданный для разработки ботов, внутренних мини-приложений и веб-игр. Благодаря ему программистам не надо разбираться в устройстве Telegram API для отправки сообщений и получения данных из чатов с пользователями в реальном времени. Достаточно отправить HTTP-запрос, получить ответ в формате JSON и обработать его

34.  Проверка взаимодействия через API с помощью метода getMe
  - GET [https://api.telegram.org/bot7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU/getMe](https://api.telegram.org/bot7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU/getMe)
   ![9](./pictures/part3_9.png)
    

5. Отправь сообщение боту (например, просто /start)

 ![10](./pictures/part3_10.png)

6. Ищи информацию о себе в ответе на метод getUpdates! Сохрани свой user_id и chat_id.

- GET [https://api.telegram.org/bot7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU/getUpdates](https://api.telegram.org/bot7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU/getUpdates)

 ![11](./pictures/part3_11.png)

user_id: 887256057 (узнала с помошью телеграм бот @getmyid_bot)
chat_id: 887256057 


7. А теперь отправь себе сообщение от имени бота (sendMessage)

 ![13](./pictures/part3_13.png)
 
 ![14](./pictures/part3_14.png)
   

8. Так-так, теперь можно отправить фотографию себе от имени бота. Потренируйся прикреплять файлы к запросу (в разделе Body через form-data)

- POST [https://api.telegram.org/bot7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU/sendPhoto?chat_id=887256057&photo=https://yac-wh-sb-prod-s3-media-07001.storage.yandexcloud.net/media/images/sfinksy6.max-2880x1820.format-jpeg_ySGiCYx.jpg](https://api.telegram.org/bot7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU/sendPhoto?chat_id=887256057&photo=https://yac-wh-sb-prod-s3-media-07001.storage.yandexcloud.net/media/images/sfinksy6.max-2880x1820.format-jpeg_ySGiCYx.jpg)
 
**Метод POST:** это способ отправки данных на сервер через интернет. Он используется, когда нужно передать информацию, например, при заполнении форм на веб-сайтах или при отправке сообщений в мессенджерах 


 ![15](./pictures/part3_15.png)

 ![16](./pictures/part3_16.png)


 
9. А что, если теперь в том же методе sendPhoto вместо фотографии прикрепить pdf-документ? Результат точно удивит!

 - POST [https://api.telegram.org/bot7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU/sendDocument?chat_id=887256057](https://api.telegram.org/bot7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU/sendDocument?chat_id=887256057)

 ![17](./pictures/part3_17.png)
 
 ![18](./pictures/part3_18.png)


10. Теперь вместо pdf-документа попробуй прикрепить docx-файл. Какой будет ответ?

 - POST [https://api.telegram.org/bot7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU/sendDocument?chat_id=887256057](https://api.telegram.org/bot7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU/sendDocument?chat_id=887256057)

  ![19](./pictures/part3_19.png)

  ![20](./pictures/part3_20.png)

11. Напоследок посмотрим, что бот может узнать о тебе. Например, твои фотографии. Попробуй отправить запрос с методом getUserProfilePhotos

Метод **getUserProfilePhotos** используется для получения фотографий профиля пользователя. 
Этот метод возвращает объект, содержащий информацию о фотографиях профиля, включая их размеры и идентификаторы

- GET [https://api.telegram.org/bot7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU/getUserProfilePhotos?user_id=887256057](https://api.telegram.org/bot7433757717:AAHQN0dam8R0fuLWJJx_tFzXwT1JA-FghWU/getUserProfilePhotos?user_id=887256057)

 ![21](./pictures/part3_21.png)


