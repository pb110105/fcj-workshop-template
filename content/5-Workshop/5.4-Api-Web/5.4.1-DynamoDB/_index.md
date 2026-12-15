---
title: "DynamoDB Table & Schema"
date: 2026-12-09
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

## 1. Create the `aqi_city` Table on AWS Console

1. Sign in to the AWS Management Console and verify the top-right Region selector is set to **Asia Pacific (Sydney) — `ap-southeast-2`**.
2. Search for **DynamoDB** → open **Tables** → click **Create table**.
3. Configure the table keys and capacity mode:
   * **Table name:** `aqi_city`
   * **Partition key:** `city` (`String`)
   * **Sort key:** `type` (`String`)
   * **Table settings:** Select **Customize settings** → **Table class:** `DynamoDB Standard` → **Read/write capacity settings:** **On-demand** *(important: On-Demand avoids provisioned capacity charges and fits within Always Free limits for low-volume reads/writes)*.
4. Leave the remaining options at defaults and click **Create table**. Wait until status becomes **Active**.

![DynamoDB Table aqi_city Settings in ap-southeast-2](/images/5-Workshop/5.4-Api-Web/dynamodb-aqi-city.png)

---

## 2. Schema Contract Between Member 3 and Member 2 (ETL Worker)

Each of the 5 supported cities (`hanoi`, `hochiminh`, `danang`, `haiphong`, `cantho`) maintains **2 items** identified by Sort Key `type`:

| `type` (Sort Key) | Purpose | Key Attributes |
| --- | --- | --- |
| `CURRENT` | Latest hourly snapshot (overwritten each hour by ETL Worker) | `city`, `type`, `date`, `timestamp`, `aqi_time`, `weather_time`, `station_id`, `station_name`, `lat`, `lon`, `source`, `aqi`, `pm25_aqi`, `pm10_aqi`, `o3_aqi`, `no2_aqi`, `so2_aqi`, `co_aqi`, `temperature_2m`, `relative_humidity_2m`, `wind_speed_10m`, `wind_direction_10m`, `precipitation`, `surface_pressure`, `updated_at` |
| `HISTORY_24H` | Rolling 24-hour trend array for Chart.js | `city`, `type`, `updated_at`, `items` (list of up to 24 maps sorted ascending by `timestamp`, deduplicated, containing `timestamp`, `aqi_time`, `aqi`, `pm25_aqi`, `pm10_aqi`, `temperature_2m`, `relative_humidity_2m`, `wind_speed_10m`, `precipitation`) |

> **Null-safe pollutant design:** Because some monitoring stations do not carry sensors for every gas (e.g., `so2_aqi` or `pm10_aqi` may be `null`), Member 2 writes `NULL` safely and Member 3's Query Lambda and frontend render `--` without breaking.

### DynamoDB `Decimal` Conversion Helper (for Member 2's Python ETL Worker)

`boto3.resource("dynamodb")` rejects native Python `float` values and requires `Decimal`. Member 3 provided a standardized `to_ddb_value()` and `write_to_dynamodb(row)` contract for Member 2 (`02-etl-dq/src/handler.py`):

```python
from decimal import Decimal

def to_ddb_value(value):
    if value is None or isinstance(value, (bool, str, Decimal, int)):
        return value
    if isinstance(value, float):
        return Decimal(str(value))
    if isinstance(value, dict):
        return {k: to_ddb_value(v) for k, v in value.items()}
    if isinstance(value, list):
        return [to_ddb_value(v) for v in value]
    return value
```

---

## 3. Seed Initial Sample Data (Parallel Development)

To build and test the Query Lambda, API Gateway, and Web Dashboard in parallel while Member 2 finishes the ETL pipeline, seed 10 initial items (`5 CURRENT + 5 HISTORY_24H`) using the helper script:

```powershell
python 03-api-web/scripts/seed_sample_data.py --table aqi_city --region ap-southeast-2
```

*(Alternatively, on the AWS Console under `aqi_city` → **Explore table items** → **Create item**, switch to **JSON view**, toggle OFF **View DynamoDB JSON**, and paste `sample_item_hanoi_current.json` and `sample_item_hanoi_history.json`.)*
