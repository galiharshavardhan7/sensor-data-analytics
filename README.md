# sensor-data-analytics

Simple Python project to simulate noisy temperature and humidity sensor data, clean it with a moving average filter, and spot sudden spikes.

## What's in here
- `01_sensor_analysis.ipynb` – generates the data, applies filtering, detects anomalies, and saves the plot
- `sensor_readings.csv` – 100 simulated sensor readings (temperature & humidity) with random noise and 3 injected spikes
- `temperature_analysis.png` – plot comparing the raw signal, filtered curve, and detected spikes

## Result
Using a 5-point moving average to smooth the noise and a rolling median threshold (±3.5 °C) catches all 3 injected temperature spikes:
- **t = 20 min:** 33.27 °C
- **t = 55 min:** 21.60 °C
- **t = 82 min:** 35.84 °C

![Temperature Analysis](temperature_analysis.png)

## How to run
```bash
pip install numpy pandas matplotlib
jupyter lab 01_sensor_analysis.ipynb
'''
Just run the cells in order to regenerate the CSV and graph.