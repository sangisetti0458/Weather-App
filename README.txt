# Weather-Based Order Delay System

## Overview
This project checks weather conditions for delivery locations using the OpenWeatherMap API and updates order statuses accordingly.

## Features
- Parallel API calls using Promise.all
- Weather-based delay detection (Rain, Snow, Extreme)
- Error handling for invalid cities
- Secure API key using .env
- Dynamic apology message generation

## How It Works
1. Reads orders from orders.json
2. Fetches weather data for each city
3. Updates status to "Delayed" if bad weather
4. Saves updated results back to JSON

## Setup

```bash
npm install
node index.js