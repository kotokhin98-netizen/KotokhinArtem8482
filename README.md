# KotokhinArtem8482 
# Приготовление чая

```mermaid
flowchart TD
    A([Начало]) --> B[Кипячение воды]
    B --> C{Есть ли чай?}
    C -->|Да| D[Заварить чай]
    C -->|Нет| E[Купить чай]
    E --> D
    D --> F[Пить чай]
    F --> G([Конец])
``` 

 ```mermaid
sequenceDiagram
    title Заказ такси
    participant Клиент
    participant Приложение
    participant Сервер
    participant Водитель

    Клиент->>Приложение: Вызвать такси
    activate Приложение
    Приложение->>Сервер: Отправить запрос
    activate Сервер
    Сервер->>Водитель: Искать водителя
    activate Водитель
    Водитель-->>Сервер: Принять заказ
    deactivate Водитель
    Сервер-->>Приложение: Подтвердить заказ
    deactivate Сервер
    Приложение-->>Клиент: Уведомить о принятии
    deactivate Приложение
    Водитель->>Клиент: Забрать клиента
```
```mermaid
graph LR
    subgraph Frontend
        A[React]
        B[Redux]
        C[Router]
    end

    subgraph Backend
        D[Node.js]
        E[Express]
        F[MongoDB]
    end

    subgraph External
        G[Stripe]
        H[SendGrid]
    end

    A --> D
    B --> D
    D --> F
    D --> G
    D --> H
    C --> A
```

```mermaid
stateDiagram-v2
    [*] --> Новый
    Новый --> Подтвержденный : клиент подтверждает
    Подтвержденный --> Оплаченный : оплата прошла
    Подтвержденный --> Отмененный : клиент отменяет

    state Оплаченный {
        [*] --> Ожидание_оплаты
        Ожидание_оплаты --> Успешная_оплата : карта принята
        Ожидание_оплаты --> Отклонённая_оплата : ошибка
    }

    Оплаченный --> Отправленный : склад отгружает
    Отправленный --> Доставленный : курьер доставил
    Доставленный --> Возвращенный : клиент возвращает

    Отмененный --> [*]
    Возвращенный --> [*]
```

```mermaid
journey
    title Покупка билетов в кино
    section Поиск фильма
      Пользователь: 5: Интересуется новинками
    section Выбор сеанса
      Пользователь: 4: Удобное время
    section Выбор мест
      Пользователь: 3: Интерфейс неочевиден
    section Оплата
      Пользователь: 2: Задержка при оплате
    section Получение билетов
      Пользователь: 5: Билет в приложении — удобно
    section Оценка
      Пользователь: 4: В целом доволен
```
```mermaid
erDiagram
    USERS ||--o{ POSTS : "пишет"
    USERS ||--o{ COMMENTS : "оставляет"
    USERS ||--o{ LIKES : "ставит"
    USERS ||--o{ SUBSCRIPTIONS : "подписывается"
    
    POSTS ||--o{ COMMENTS : "содержит"
    POSTS ||--o{ LIKES : "получает"

    USERS {
        string id PK
        string name
        string email
    }
    
    POSTS {
        string id PK
        string content
        string author_id FK
    }
    
    COMMENTS {
        string id PK
        string content
        string post_id FK
        string author_id FK
    }
    
    LIKES {
        string user_id FK
        string post_id FK
    }
    
    SUBSCRIPTIONS {
        string follower_id FK
        string followee_id FK
    }
```
```mermaid
flowchart TD
    S([Старт]) --> A[Выбор ресторана]
    A --> B[Выбор блюд]
    B --> C{Есть ли скидка?}
    C -->|Да| D[Применить промокод]
    C -->|Нет| E[Перейти к оплате]
    D --> E
    E --> F[Выбор способа оплаты]
    F --> G[Оформление заказа]
    G --> H[Ожидание доставки]
    H --> I[Получение заказа]
    I --> J{Доволен?}
    J -->|Да| K[Оставить отзыв]
    J -->|Нет| L[Связаться с поддержкой]
    K --> M([Конец])
    L --> M
```
```mermaid
pie title Распределение автомобилей на российском рынке
    "Иномарки" : 65
    "Отечественные" : 25
    "Совместное производство" : 10
```