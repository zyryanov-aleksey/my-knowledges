---
agent-desc: "
Обязательные правила при написании Java-кода.

Правила применения модульной/package-by-feature архитектуры.
Правила организации бизнес-модулей и их взаимодействия.
Правила расположения классов внутри бизнес-модулей.
Правила инкапсуляции классов, конструкторов и методов.

(Стандарты написания и ревью Java-кода;
Верификация модульной архитектуры;
Контроль межмодульных зависимостей;
Контроль visibility/access modifiers;
Spring Modulith / Modular Monolith;)
"
---

# Модульная/package-by-feature архитектура

Модульная архитектура замечательно подходит для болиших приложений (более 200 классов).

Важная статья для изучения и пониманя принципов модульной архитектуры, **обязательно к прочтению**: https://phauer.com/2020/package-by-feature/

Чего необходимо придерживаться:

- Каждый модуль владеет своей бизнес-логикой, моделями и доступом к данным.
- Внутри модуля необходимо придерживаться правил package-by-layer архитектуры, за исключением компонентов, требующих package-private инкапсуляции.
- Если domain пакет сильно разросся(более 20 классов, то необходимо предложить разделить модуль на 2 части)
- Не выделять модули исключительно по наличию Entity или таблицы в БД.

## Структура package-by-feature приложения

Как должна выглядеть идеальная архитектура:

```
├── order/
│   ├── package-info.java
│   ├── OrderModuleApi.java                     # Публичный контракт модуля (либо синхронный метод, либо асинхронный listener)
│   ├── OrderModuleData.java                    # Публичная модель данных
│   ├── OrderRequstModuleData.java              # Публичная модель запроса
│   ├── OrderResponseModuleData.java            # Публичная модель ответа
│   ├── OrderModuleEventData.java               # Публичное бизнес-событие
│   ├── OrderModuleException.java               # Публичное исключение для обработки
│   ├── service/                                # внутренняя реализация модуля (соответсвие package-by-layer архитектуре)
│   │   └── ...
│   ├── http/                                   # http обработчики (соответсвие package-by-layer архитектуре)
│   │   └── ...
│   ├── repository/                             # grpc обработчики (соответсвие package-by-layer архитектуре)
│   │   └── ...
│   └── *и другие основные пакеты*              # структура всех внутренних пакетов реализации должна соответсвовать package-by-layer архитектуре
│       └── ...
├── ../
│   ├── ..ModuleApi.java
│   ├── ..ModuleDto.java
│   ├── ..ModuleEventDto.java
│   └── service/
│       └── ...
├── customer/
│   ├── CustomerModuleApi.java
│   └── service/
│       └── ...
├── shared/                           # Общие технические компоненты
├── configuration/                    # Глобальная Spring-конфигурация
└── ..Application.java
```


## Направление зависимостей

### Внутри модуля

```
ModuleApi ───────┐
RestController ──┤
GrpcHandler ─────┼──> Service ──┬──> Repository
Scheduler ───────┤              ├──> IntegrationService ──> IntegrationApi
Batch ───────────┘              └──> Другой ModuleApi
```

### Между модулями

```
order.domain.OrderService
    └──> payment.PaymentModuleApi
             └──> payment.domain.PaymentService
                      └──> payment.domain.PaymentCrudRepository
```

Правила:

- Межмодульные зависимости - только через публичный контракт модуля.
- Не обращаться к Service, Repository, Entity, Mapper и т.д. другого модуля напрямую.
- Не допускать циклических зависимостей между модулями.
- Entity и транспортные модели не должны пересекать границы модулей.
- Не расширять visibility компонента исключительно ради удобства вызова.

## Правила модулей и пакетов

### Application

- `@SpringBootApplication` в корне приложения.
- Дополнительные `@Enable*` и настройки — в Configuration.
- Без бизнес-логики.

### Корень модуля или ..ModuleApi

#### Корневой пакет - api модуля

- `..ModuleApi` — публичный межмодульный контракт (фасад).
- Вход/выход: публичные `..EventModuleData`, `..ModuleData`, `..ModuleException`.
- Делегировать бизнес-операции в Service.
- Не создавать Interface + Impl без необходимости.
- В корне модуля размещать только публичный контракт, его модели и бизнес-события.
- Не создавать ModuleApi, если отсутствуют внешние потребители модуля.
  
Основные сущности модуля:

##### ..ModuleApi

Точка входа в модуль - принимает входящие запросы из дргуих модулей посредством синхронных и асинхронных вызовов.

- синхронные публичные методы
- асинхронные методы, помеченные как @ApplicationModuleListener
  - Каждый асинхронный метод должен иметь свой Executor pool

Структура ..ModuleApi:

```java
@Slf4j
@Component
@RequiredArgsConstructor(access = PACKAGE)
public class OrderModuleApi {

    private final BiometryTemplateResultService templateResultService;
    
    @ApplicationModuleListener
    @Async(BiometryAdditionListenerExecutorConfiguration.CREATE_ORDER_LISTENER_EXECUTOR)
    public void createOrder(CreateOrderModuleEventData event) {
        log.debug("Начало работы createOrder с параметрами: event = {}", event);

        Assert.notNull(event, "Результат экстракции не должен быть null");
        orderCreationService.create(event);
    }

}
```


##### ..ModuleData 

Данные, которые используются для взаимодействия между сервисами (public records)

Имена должна заканчиваться на: `..RequestModuleData`, `..ResponseModuleData`, `..ModuleData`)

##### ..ModuleEventData

Данные, которые используются для **асинхронного** взаимодействия между сервисами (public records)

Имена должна заканчиваться на: `..ModuleEventData`

##### ..ModuleException

Ошибки, которые возникают в результате работы **синхронного** метода модуя.

Имена должны заканчиваться на `..ModuleException`

#### Основные пакеты

Основные пакеты: `service`, `repository`, `http`, `grpc`, и тому подобные. Должны соответсвовать структуре package-by-layer описанной в [package-by-layer.md](/java/codestyle/programming-practices/application-architecture/package-by-layer.md)

### shared модуль

- Только действительно общие технические компоненты.
- Без бизнес-логики отдельных модулей.
- Без общих бизнес-репозиториев, Entity и Service.
- Shared не должен зависеть от бизнес-модулей.
- Не выносить компонент в shared только из-за похожего кода.
- структуру внутри shared пакета реализовывать по правилам архитектуры [package-by-layer.md](/java/codestyle/programming-practices/application-architecture/package-by-layer.md)

### configuration модуль (+configuration/properties)

- Bean definitions, `@Enable*`, инфраструктурные настройки.
- `@ConfigurationProperties` + validation.
- Configuration — package-private по умолчанию.
- Настройки модуля хранить внутри модуля.
- Не хардкодить параметры окружения и секреты.
- Без бизнес-логики.


## Visibility / Access modifiers

Инкапсуляция на уровне Java обязательна.

Все верхние классы модуля (ModuleData, ModuleApi, и т.д.) должны быть публичными и неизменяемыми, все внутрении реализации должны быть максимально скрытыми, насколько это возможно (следовать рекомендациям package-by-layer)

## Владение данными

- Каждый модуль владеет своими данными и операциями их изменения.
- Не изменять данные другого модуля напрямую через SQL/JPA.
- При одинаковых именах Spring-компонентов учитывать конфликты bean names, JPA entity names и qualifiers.
- Общие схемы БД не отменяют границы владения данными.

## Межмодульное взаимодействие

- Синхронные бизнес-операции — через ModuleApi.
- Реакция на бизнес-факты — через события при необходимости.
- События именовать по произошедшему факту:`OrderCreatedModuleEventData`, `PaymentCompletedModuleEventData`.

## Spring Modulith / Architecture verification

Обязательно изучить документацию Spring Modulith: https://docs.spring.io/spring-modulith/reference/fundamentals.html

- Обязательно именовать модули с помощью `@ApplicationModule(...)`
- Не использовать allowedDependencies у `@ApplicationModule(...)`

## How-to: добавление новой функциональности в package-by-feature приложение

1. Определить бизнес-модуль — владелец функциональности.
2. Найти существующие бизнес-операции, Domain-модели и ModuleApi.
3. Реализовать бизнес-операцию в Service внутри пакета domain.
4. Добавить Repository, Entity, Domain и Mapper при необходимости.
5. При взаимодействии с внешней системой использовать IntegrationService + IntegrationApi.
6. При взаимодействии с другим модулем использовать его ModuleApi или бизнес-события.
7. При необходимости расширить публичный контракт своего модуля: ModuleApi, ModuleData, ModuleEventData, ModuleException.
8. Реализовать входной адаптер (REST, gRPC, Scheduler, Batch) и транспортный mapping.
9. Проверить visibility классов, конструкторов, методов и полей.
10. Проверить направление зависимостей, владение данными и транзакционные границы.
11. Добавить релевантные тесты и запустить архитектурную верификацию Spring Modulith.
12. Если domain содержит более 20 классов — предложить разделение модуля по бизнес-ответственности.