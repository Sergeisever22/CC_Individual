# Практическая работа: Автоматический анализ и модерация изображений с помощью Amazon Rekognition

**Цель работы:** Настроить бессерверный пайплайн обработки изображений в регионе `eu-central-1` (Франкфурт), который при загрузке фотографии в Amazon S3 автоматически определяет объекты на снимке, проверяет изображение на наличие нежелательного контента с помощью **Amazon Rekognition** и записывает результат в логи Amazon CloudWatch без использования статических ключей доступа.

**Источник базового руководства:** Официальная документация AWS — [Tutorial: Using AWS Lambda with Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example.html) и [Amazon Rekognition Developer Guide — Detecting Labels](https://docs.aws.amazon.com/rekognition/latest/dg/labels-detect-labels-image.html).  
*Сценарий адаптирован под задачу автоматической модерации и тегирования медиафайлов с использованием единой функции на Python (`boto3`), двух методов анализа (`DetectLabels` и `DetectModerationLabels`) и тегирования ресурсов.*

---

## Что нужно перед началом

1. Аккаунт AWS с активным бюджетом **ZeroSpend** (из ЛР2).
2. Выбранный регион консоли AWS: **Europe (Frankfurt) `eu-central-1`**.
3. Любое тестовое изображение в формате `.jpg` или `.png` размером до 5 МБ (например, фото улицы, автомобиля или рабочего стола) для успешного теста.
4. Небольшой текстовый файл (`test.txt`), переименованный в `broken.jpg`, для проверки обработки ошибок.
5. **Правило именования и тегирования:** Все создаваемые ресурсы должны начинаться с префикса `ind-` и иметь тег `Lab` со значением `individual`.

---

## Шаг 1. Создание S3-бакета для загрузки изображений

1. Откройте консоль **Amazon S3** (убедитесь, что выбран регион `eu-central-1`).
2. Нажмите **Create bucket**.
3. Укажите имя бакета: `ind-rekognition-media-<ваше-имя-или-ник>` (имя должно быть глобально уникальным, например `ind-rekognition-media-severchenko`).
4. Оставьте настройки блокировки публичного доступа (**Block all public access**) включёнными.
5. В разделе **Tags** нажмите **Add tag** и добавьте:
   - **Key:** `Lab`
   - **Value:** `individual`
6. Нажмите **Create bucket**.

---

## Шаг 2. Создание IAM-роли для AWS Lambda (без ключей доступа)

Чтобы Lambda могла читать файлы из S3, вызывать Amazon Rekognition и писать логи в CloudWatch, создадим IAM-роль (статические Access Key не используются).

1. Откройте консоль **IAM** → **Roles** → **Create role**.
2. В разделе **Trusted entity type** выберите **AWS service**, в списке сервисов — **Lambda**, нажмите **Next**.
3. На странице **Add permissions** найдите и отметьте три управляемые политики (для учебной практики):
   - `AWSLambdaBasicExecutionRole` (запись логов в CloudWatch Logs);
   - `AmazonS3ReadOnlyAccess` (чтение загружаемых объектов из S3);
   - `AmazonRekognitionReadOnlyAccess` (вызов API анализа изображений `DetectLabels` и `DetectModerationLabels`).
   *(Примечание: в production-среде политику S3 следует ограничить конкретным ARN бакета `ind-rekognition-media-*` по принципу наименьших привилегий).*
4. Нажмите **Next**.
5. Укажите **Role name**: `ind-rekognition-lambda-role`.
6. В разделе **Add tags** добавьте тег: **Key** = `Lab`, **Value** = `individual`.
7. Нажмите **Create role**.

---

## Шаг 3. Создание и настройка функции AWS Lambda

1. Откройте консоль **AWS Lambda** (`eu-central-1`) → **Create function**.
2. Выберите **Author from scratch**.
3. Заполните параметры:
   - **Function name:** `ind-image-analyzer`
   - **Runtime:** `Python 3.12` (или актуальная версия Python 3.x)
   - **Architecture:** `x86_64`
4. Раскройте **Additional settings**, включи переключатель Custom execution role и укажите `ind-rekognition-lambda-role`.
5. Нажмите **Create function**.
6. Перейдите на вкладку **Configuration** → **Tags** → **Manage tags** и добавьте тег `Lab` = `individual`.
7. Перейдите на вкладку **Configuration** → **General configuration** → **Edit** и увеличьте **Timeout** с 3 секунд до **15 секунд** (чтобы вызов API Rekognition гарантированно успевал завершиться при холодном старте), затем нажмите **Save**.
8. Перейдите на вкладку **Code**, замените содержимое `lambda_function.py` на следующий код и нажмите **Deploy**:

```python
import json
import urllib.parse
import boto3
from botocore.exceptions import ClientError

rekognition = boto3.client('rekognition')

def lambda_handler(event, context):
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = urllib.parse.unquote_plus(event['Records'][0]['s3']['object']['key'], encoding='utf-8')
    
    print(f"[INFO] Начат анализ файла s3://{bucket}/{key}")
    
    try:
        labels_response = rekognition.detect_labels(
            Image={'S3Object': {'Bucket': bucket, 'Name': key}},
            MaxLabels=5,
            MinConfidence=75.0
        )
        
        detected = [
            f"{label['Name']} ({label['Confidence']:.1f}%)"
            for label in labels_response['Labels']
        ]
        print(f"[RESULT] Найденные объекты: {', '.join(detected) if detected else 'объекты не найдены'}")
        
        moderation_response = rekognition.detect_moderation_labels(
            Image={'S3Object': {'Bucket': bucket, 'Name': key}},
            MinConfidence=70.0
        )
        
        mod_labels = [
            f"{m['Name']} ({m['Confidence']:.1f}%)"
            for m in moderation_response['ModerationLabels']
        ]
        
        if mod_labels:
            print(f"[MODERATION WARNING] Обнаружен нежелательный контент: {', '.join(mod_labels)}")
        else:
            print("[MODERATION OK] Контент прошёл проверку безопасности.")
            
        return {
            'statusCode': 200,
            'body': json.dumps({
                'file': key,
                'labels': detected,
                'moderation': mod_labels
            }, ensure_ascii=False)
        }
        
    except ClientError as e:
        error_code = e.response['Error']['Code']
        error_msg = e.response['Error']['Message']
        print(f"[AWS ERROR] Код: {error_code} | Сообщение: {error_msg}")
        raise e