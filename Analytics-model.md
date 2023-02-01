# Опис
Тут представлений механізм логування і збору даних для аналізу і аналітики. Основним інструментом збору даних який я використовую є OpenTelemetry.

## Ініціалізація Метрики
Для того, щоб розпочати використовувати засоби метрики OpenTelemetry, необхідно встановити всі необхідні пакети

npm install \
   @opentelemetry/api \
   @opentelemetry/resources \
   @opentelemetry/semantic-conventions \
   @opentelemetry/sdk-metrics \
   @opentelemetry/instrumentation

Дальше був створений окремий файл instrumentation.js в якому проводиться уся ініціалізація

![code 1](https://github.com/prochk/service_center_manager/blob/main/code1.png)

Тепер в, будь якій частині коду я можу використовувати Meter

![code 2](https://github.com/prochk/service_center_manager/blob/main/code2.png)


## Збір даних
В мому застосунку збираються такі дані:
* кількість створених замовлень
* кількість успішно завершених замовлень
* кількість видалених замовлень

Збір відбувається за допомогою класу Counter
![code 3](https://github.com/prochk/service_center_manager/blob/main/code3.png)


Дані зібрані таким чином можна вигружати в Jaeger де в свою чергу можна проводити їх візуальний аналіз.