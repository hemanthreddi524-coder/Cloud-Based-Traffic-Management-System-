# 🚦 Cloud-Based Traffic Management System

**Student:** Hemanth | **Tech:** HTML, CSS, JavaScript | **Deployment:** GitHub Pages / Cloud

## What it Does
Real-time traffic analytics system with Ingestion, Processing & Dashboard - Like Google Maps Traffic!

## Features
- Live Dashboard: Total Vehicles, Avg Speed, Congestion %, Active Incidents - Updates every 3 sec
- 6 Junctions: Brodipet, KPHB, Benz Circle, Lakshmipuram, Hitech City, MG Road
- Traffic Levels: LOW (Green) / MODERATE (Yellow) / HIGH (Red) based on Speed
- Smart Signals: Auto-suggests Green Time based on traffic - Apply button
- Incident Management: Report Incident + Simulate Incident + Police Alert
- Filter by Area (Guntur / Hyderabad / Vijayawada) + Sort by Traffic / Speed
- Export Report: Download Traffic Report as JSON

## How to Run
1. Open `index.html` OR
2. GitHub Pages Live Link
3. Click Start Live Stream - Data updates every 3 sec

## Cloud Architecture (Streaming Pipeline)
- Ingestion: Sensors / Cameras / GPS → AWS Kinesis / IoT Core
- Processing: AWS Lambda / Spark → Calculates Speed, Congestion
- Storage: DynamoDB / BigQuery for History
- Dashboard: This Page - Real-time Visualization
- Action: Smart Signals + Alerts to Traffic Police

## Real-World Use
Improved urban traffic flow & reduced congestion. Real-time monitoring & decision support for city planners.
