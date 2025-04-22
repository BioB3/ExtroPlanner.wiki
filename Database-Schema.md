# Overview

The database schema consists of 3 tables
- Data integration table (Weather_cleaned): Contains aggregated records from the Sensor and API tables in a 30 minute frequency.
- API table (weather_api): Contains weather data fetched from [Open Weather API](https://openweathermap.org/current) current weather data API.
- Sensor table (weather_sensor): Contains weather data read from data acquisition devices.

# Schema
## weather_cleaned

![image](https://github.com/user-attachments/assets/91bf7342-fa4d-4d6f-8442-804d873e9a62)


## weather_api

![image](https://github.com/user-attachments/assets/80fa4a8b-62f0-4d50-8f3d-5e48debbb226)

## weather_sensor

![image](https://github.com/user-attachments/assets/95b05990-076f-43ba-ba7c-1dc6bc552db8)


# Setup
## weather_cleaned table
```sql
CREATE TABLE `weather_cleaned` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `ts` TIMESTAMP NOT NULL,
  `location` VARCHAR(255) NOT NULL,
  `wind_sp` FLOAT,
  `wind_deg` INT,
  `pressure` FLOAT,
  `temperature` FLOAT,
  `humidity` FLOAT,
  `cloud_per` FLOAT,
  `rain_amt` FLOAT,
  `weather` VARCHAR(255)
);
```

## weather_api table
```sql
CREATE TABLE `weather_api` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `ts` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `latitude` FLOAT,
  `longitude` FLOAT,
  `wind_sp` FLOAT,
  `wind_deg` INT,
  `pressure` FLOAT,
  `temperature` FLOAT,
  `humidity` FLOAT,
  `cloud_per` FLOAT,
  `rain_amt` FLOAT DEFAULT '0',
  `weather` VARCHAR(50)
);
```

## weather_sensor table
```sql
CREATE TABLE `weather_sensor`(
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `ts` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `latitude` FLOAT,
  `longitude` FLOAT,
  `temperature` FLOAT,
  `humidity` FLOAT,
  `co` FLOAT
);
```
