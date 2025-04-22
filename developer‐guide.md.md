# Документация разработчика: Поисковая система

## Обзор проекта
Проект представляет собой поисковую систему с расширенными функциями, такими как автодополнение, голосовой поиск, поиск по изображениям и персонализация. Ниже описаны запланированные функции, их техническая реализация и зависимости.

## Функционал

### 1. Автодополнение
- **Frontend**:
  - `vue3-easy-typeahead`: Библиотека для автодополнения в Vue 3.
  - `@trevoreyre/autocomplete-vue`: Альтернативная библиотека для автодополнения.
- **Backend**:
  - `ElasticSearch`: Для полнотекстового поиска и автодополнения.
  - `Lunr.js`: Легковесная библиотека для поиска на стороне клиента.
  - `Meilisearch`: Современный движок для быстрого поиска.
- **API Эндпоинты**:
  - `GET /autocomplete?query={string}`: Возвращает список предложений для автодополнения.

### 2. Поиск по синонимам
- **Backend**:
  - `WordNet`: База данных для поиска синонимов.
  - `natural`: Библиотека NLP для обработки текста.
  - `ElasticSearch`: Использование встроенных синонимичных баз.
- **API**:
  - `Datamuse API`: Внешний API для поиска синонимов.
- **API Эндпоинты**:
  - `GET /synonyms?word={string}`: Возвращает список синонимов для слова.

### 3. Поиск по голосовому запросу
- **Frontend**:
  - `Web Speech API`: Для распознавания речи в браузере.
- **Альтернативные API**:
  - `Google Speech-to-Text API`: Облачный сервис для распознавания речи.
  - `Deepgram`: Альтернативный сервис для обработки голоса.
- **API Эндпоинты**:
  - `POST /voice-search`: Принимает аудиоданные и возвращает текстовый запрос.

### 4. Фильтры и сортировка
- **Frontend**:
  - `Vue Multiselect`: Компонент для выбора фильтров.
  - `vue-good-table`: Таблица для отображения и сортировки результатов.
- **Backend**:
  - `PostgreSQL/Sequelize`: SQL-запросы с индексами для фильтрации.
  - `ElasticSearch`: Для сложных фильтров и сортировки.
- **API Эндпоинты**:
  - `GET /search?query={string}&filters={json}&sort={string}`: Возвращает отфильтрованные и отсортированные результаты.

### 5. Поиск по изображениям
- **Backend**:
  - `TensorFlow.js`: Для анализа изображений.
  - `OpenCV.js`: Для обработки изображений.
  - `Google Cloud Vision API`: Облачный сервис для распознавания объектов.
- **API Эндпоинты**:
  - `POST /image-search`: Принимает изображение и возвращает результаты поиска.

### 6. История и избранное
- **Backend**:
  - `PostgreSQL/MongoDB`: Хранение пользовательских данных.
- **Frontend**:
  - `LocalStorage/IndexedDB`: Локальное хранение на стороне клиента.
- **API Эндпоинты**:
  - `GET /history`: Возвращает историю запросов пользователя.
  - `POST /favorites`: Добавляет результат в избранное.

### 7. Горячие клавиши
- **Frontend**:
  - `hotkeys-js`: Библиотека для управления горячими клавишами.
- **Пример реализации**:
  - `Ctrl + /`: Фокус на строку поиска.
  - `Ctrl + S`: Сохранение результата в избранное.

### 8. Тематические подсказки
- **Backend**:
  - `FastText`: Для классификации текста по темам.
- **API**:
  - `Google NLP API`: Для анализа текста.
  - `Hugging Face Transformers`: Для обработки текста.
- **API Эндпоинты**:
  - `GET /suggestions?query={string}`: Возвращает тематические подсказки.

### 9. Анализатор частых ошибок
- **Backend**:
  - `Typo.js`: Для проверки орфографии.
  - `Hunspell`: Для исправления ошибок.
  - `SymSpell`: Для быстрого поиска исправлений.
- **API Эндпоинты**:
  - `GET /spellcheck?text={string}`: Возвращает исправленный текст.

### 10. Поиск по контексту (AI/NLP)
- **Backend**:
  - `OpenAI API`: Для анализа контекста.
  - `Hugging Face Transformers`: Для обработки текста.
  - `BERT`: Для понимания контекста.
- **API Эндпоинты**:
  - `GET /context-search?query={string}`: Возвращает результаты с учетом контекста.

### 11. Темная тема
- **Frontend**:
  - `CSS-переключатели`: Для смены темы.
  - `VueUse useDark()`: Для автоматического переключения темы.
- **Пример реализации**:
  - Переключатель темы в настройках пользователя.

### 12. Интеграция с API (Википедия, Google Translate)
- **API**:
  - `Wikipedia API`: Для получения статей.
  - `Google Translate API`: Для перевода текста.
- **API Эндпоинты**:
  - `GET /wiki?query={string}`: Возвращает статьи из Википедии.
  - `GET /translate?text={string}&lang={string}`: Возвращает переведенный текст.

### 13. Поиск внутри документов (PDF, TXT, DOCX)
- **Frontend**:
  - `pdf.js`: Для работы с PDF.
- **Backend**:
  - `Mammoth.js`: Для извлечения текста из DOCX.
  - `Tesseract.js`: Для OCR.
- **API Эндпоинты**:
  - `POST /document-search`: Принимает файл и возвращает результаты поиска.

### 14. Настраиваемый UI (темы, шрифты)
- **Frontend**:
  - `CSS-переменные`: Для настройки стилей.
  - `Tailwind CSS`: Для упрощения стилизации.
  - `VueUse usePreferredColorScheme()`: Для адаптации к системным настройкам.
- **Пример реализации**:
  - Панель настроек с выбором темы и шрифта.

### 15. Личный кабинет (авторизация, предпочтения, история)
- **Backend**:
  - `jsonwebtoken (JWT)`: Для аутентификации.
  - `OAuth2`: Для авторизации через сторонние сервисы.
- **Frontend**:
  - `Vuex/Pinia`: Для управления состоянием.
- **API Эндпоинты**:
  - `POST /register`: Регистрация пользователя.
  - `POST /login`: Авторизация пользователя.
  - `GET /profile`: Получение данных профиля.

## Зависимости
- **Frontend**: Vue 3, vue3-easy-typeahead, @trevoreyre/autocomplete-vue, Vue Multiselect, vue-good-table, hotkeys-js, VueUse, Tailwind CSS, pdf.js, Vuex/Pinia.
- **Backend**: Express, ElasticSearch, Lunr.js, Meilisearch, WordNet, natural, TensorFlow.js, OpenCV.js, FastText, Typo.js, Hunspell, SymSpell, OpenAI API, Hugging Face Transformers, BERT, jsonwebtoken, OAuth2, Mammoth.js, Tesseract.js, PostgreSQL/MongoDB, Sequelize.
- **API**: Datamuse API, Google Speech-to-Text API, Deepgram, Google Cloud Vision API, Google NLP API, Wikipedia API, Google Translate API.

## Установка и запуск
1. Установите зависимости: `npm install`.
2. Настройте переменные окружения в `server/config/config.json`.
3. Запустите сервер: `npm run start`.
4. Frontend доступен по адресу `http://localhost:8080`.