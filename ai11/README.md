# Прогноз стоимости квартир

Приложение состоит из трёх частей:

- **React** — сайт, с которым работает пользователь;
- **ASP.NET Core Web API** — принимает запросы от сайта и передаёт их в FastAPI;
- **Python FastAPI** — хранит данные, обучает модель и делает прогноз.

## Как запустить

Запускайте части по порядку, каждую в своём терминале.

### 1. FastAPI

```powershell
cd "APIs/ai11_fastAPI"
pip install -r requirements.txt
uvicorn main:app --port 8000
```

Сервер запустится на http://localhost:8000

### 2. ASP.NET Core Web API

```powershell
cd "APIs/Price Prediction Web Api/Price Prediction Web API"
dotnet run
```

Сервер запустится на http://localhost:5224

### 3. React

```powershell
cd "UI/Price prediction site"
npm install
npm run dev
```

Откройте сайт по адресу http://localhost:5173

- главная страница — прогноз цены квартиры;
- страница «Управление данными» — добавление квартиры, импорт CSV и кнопка Retrain.

## Endpoints

| Что делает | ASP.NET Core Web API | FastAPI |
|---|---|---|
| Прогноз цены | `POST /api/AI` | `POST /predict` |
| Добавить квартиру | `POST /api/AI/apartments` | `POST /apartments` |
| Импорт CSV | `POST /api/AI/apartments/import` | `POST /apartments/import` |
| Переобучить модель | `POST /api/AI/retrain` | `POST /retrain` |

- **Прогноз цены** — получает параметры квартиры и возвращает предсказанную цену.
- **Добавить квартиру** — получает квартиру с известной ценой и дописывает её в конец `data/housing_az_realistic.csv`.
- **Импорт CSV** — получает CSV-файл и дописывает все его строки в конец основного датасета.
- **Переобучить модель** — заново обучает модель на актуальных данных и возвращает метрики MAE, MSE, RMSE и R².
  Новая модель начинает работать сразу, без перезапуска сервера.

Пример запроса для добавления квартиры:

```json
{ "bedrooms": 2, "bathrooms": 1, "sqm": 75.5, "city": "Ganja", "priceAZN": 133000 }
```

## Пример CSV для импорта

Готовый файл лежит в [`data/import_example.csv`](data/import_example.csv):

```csv
PriceAZN,Bedrooms,Bathrooms,Sqm,City
250000,3,2,110,Baku
145000,2,1,85,Sumqayit
98000,1,1,52,Ganja
310000,4,2,140,Baku
120500,2,1,70,Mingachevir
175000,3,1,95,Sumqayit
89000,1,1,48,Lankaran
210000,3,2,105,Baku
132000,2,2,80,Ganja
405000,5,3,190,Baku
76000,1,1,45,Shaki
158000,2,1,88,Baku
```

## Скриншоты

### Цена на квартиру до обучения

![alt text](image.png)

### Добавление квартиры

![alt text](image-1.png)

![alt text](image-2.png)

### Импорт CSV

![alt text](image-3.png)

![alt text](image-4.png)

### Результат переобучения

![alt text](image-5.png)

### Цена на квартиру после обучения

![alt text](image-6.png)