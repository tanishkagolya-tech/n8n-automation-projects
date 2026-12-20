# Jaipur Weather Tracker

My first n8n automation project.

## Description
This workflow automatically collects Jaipur's weather data every day at 9:00 AM (IST) using the Open-Meteo API.

## Data Collected
- Temperature
- Relative Humidity
- Feels-like Temperature
- Wind Speed
- Recorded Timestamp

## Workflow Tools
- n8n
- Open-Meteo API
- n8n Data Tables

## Workflow Steps
1. Schedule Trigger runs daily at 9 AM.
2. HTTP Request fetches Jaipur weather data.
3. Edit Fields extracts the required values.
4. Data Table stores the weather record.

## Schedule
Daily at 9:00 AM IST.

## Status
Published and tested.
