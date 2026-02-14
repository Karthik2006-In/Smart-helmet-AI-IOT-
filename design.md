# MineGuard – AI + GenAI Smart Helmet Safety Monitoring System

## Design Document

**Version**: 1.0  
**Date**: February 14, 2026  
**Status**: Hackathon Design Specification

---

## 1. System Architecture Overview

### 1.1 High-Level Architecture

MineGuard follows a distributed IoT architecture with edge intelligence and cloud/local processing:

```
┌─────────────────────────────────────────────────────────────────┐
│                        SMART HELMET (Edge)                       │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Sensors    │───▶│    ESP32     │───▶│   Speaker    │      │
│  │ CH4,CO,Temp, │    │ Microctrlr   │    │ (Voice Alert)│      │
│  │ Humidity,    │    │              │    └──────────────┘      │
│  │ MPU6050      │    │              │                          │
│  └──────────────┘    └──────┬───────┘                          │
└─────────────────────────────┼──────────────────────────────────┘
                              │ Bluetooth/WiFi
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BACKEND SERVER (Local/Cloud)                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │ Data         │───▶│ Risk Engine  │───▶│ GenAI Module │      │
│  │ Ingestion    │    │ (Prediction) │    │ (Explanation)│      │
│  └──────────────┘    └──────────────┘    └──────┬───────┘      │
│         │                    │                   │              │
│         ▼                    ▼                   ▼              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Storage    │    │ Alert Engine │    │ Report Gen   │      │
│  │ (SQLite/CSV) │    │              │    │              │      │
│  └──────────────┘    └──────┬───────┘    └──────────────┘      │
└─────────────────────────────┼──────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    DASHBOARD (Web Interface)                     │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │ Live Monitor │    │ Trend Graphs │    │ Alert Feed   │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│  ┌──────────────┐    ┌──────────────┐                          │
│  │ GenAI Report │    │ Worker Status│                          │
│  └──────────────┘    └──────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 End-to-End Data Flow

