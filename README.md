# 🚆 TravelSchedule — Расписание путешествий

**TravelSchedule** — iOS-приложение для поиска маршрутов и просмотра расписания транспорта с использованием API Яндекс Расписаний.

Приложение позволяет выбирать города и станции отправления и прибытия, искать доступные рейсы, фильтровать результаты и просматривать информацию о перевозчиках.


## 📱 Основные возможности

### Поиск маршрутов
- Выбор городов и станций отправления и прибытия.
- Поиск городов и станций по названию.
- Обмен пунктов отправления и прибытия местами.
- Получение расписания рейсов через API Яндекс Расписаний.

### Просмотр расписания
- Отображение рейсов с указанием времени отправления и прибытия, продолжительности поездки и перевозчика.
- Фильтрация рейсов по времени отправления и наличию пересадок.
- Просмотр информации о перевозчике: название, логотип, электронная почта и телефон.
- Отображение сообщения при отсутствии подходящих рейсов.

### Обработка сетевых состояний
- Индикация загрузки данных.
- Отдельные экраны для отсутствия интернета и ошибок сервера.
- Обновление интерфейса в зависимости от состояния сетевого запроса.

### Дополнительные возможности
- Интерактивные Stories с автоматическим переключением, индикатором прогресса и отметкой просмотренных историй.
- Переключение светлой и тёмной тем через настройки приложения.
- Сохранение выбранной темы между запусками.
- Просмотр пользовательского соглашения во встроенном WebView.

## 🛠 Технологический стек

- **Язык:** Swift
- **UI:** SwiftUI
- **Архитектура:** MVVM
- **Работа с сетью:** REST API, Yandex Rasp API, Swift OpenAPI Generator, OpenAPI Runtime, OpenAPI URLSession
- **Асинхронность:** Swift Concurrency (`async/await`, `actor`)
- **Реактивное программирование:** Combine
- **Хранение настроек:** UserDefaults
- **Веб-контент:** WebKit (`WKWebView`, `UIViewRepresentable`)
- **Управление зависимостями:** Swift Package Manager
- **Минимальная версия iOS:** 17.0


<h2 align="center">📱 Скриншоты приложения</h2>

<p align="center">
  <img src="https://github.com/user-attachments/assets/17a2412d-70e0-4143-9a5f-8d1d1b18cc87" width="29%" alt="Экран 1">
  <img src="https://github.com/user-attachments/assets/48b585ad-680a-4bf0-be00-c815573527f3" width="29%" alt="Экран 2">
  <img src="https://github.com/user-attachments/assets/893c9c5f-145a-4dd0-95a4-e81f21450881" width="29%" alt="Экран 3">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/77d762ab-9688-4470-94ce-5b18fc1e12d4" width="29%" alt="Экран 4">
  <img src="https://github.com/user-attachments/assets/eeacc4f8-c033-4fde-8c40-5a7c1b5da4bc" width="29%" alt="Экран 5">
  <img src="https://github.com/user-attachments/assets/4217c7e9-6b5d-4e31-9695-c8b14e2755b7" width="29%" alt="Экран 6">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c13e7767-2420-432b-9b73-5b3fac738758" width="29%" alt="Экран 7">
  <img src="https://github.com/user-attachments/assets/80d2a49e-3cc2-4395-b382-9a44f5b50e70" width="29%" alt="Экран 8">
  <img src="https://github.com/user-attachments/assets/5139e8ac-f5d2-4d2b-b035-bd51b1f8b542" width="29%" alt="Экран 9">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/36c9bf3d-1e5a-4a1b-965a-b487c831ddda" width="29%" alt="Экран 10">
  <img src="https://github.com/user-attachments/assets/22844969-8903-4112-addf-ac96e79530d4" width="29%" alt="Экран 11">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/e33953ba-921b-4a92-9292-667def12c01e" width="29%" alt="Экран 12">
  <img src="https://github.com/user-attachments/assets/48cdbaf9-3da0-4fcd-875a-099a5e1a555d" width="29%" alt="Экран 13">
</p>







