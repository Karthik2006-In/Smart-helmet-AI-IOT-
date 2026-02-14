# MineGuard – Smart Helmet Safety Monitoring System for Underground Coal Mines

## 1. Overview

MineGuard is an AI-powered IoT smart helmet solution designed to enhance safety in underground coal mining operations. The system integrates multiple environmental sensors (methane, carbon monoxide, temperature, humidity, oxygen levels) and motion sensors (fall detection) into a mining helmet connected via ESP32 microcontroller. Real-time data is transmitted to a monitoring dashboard where AI/GenAI models provide predictive alerts, trend analysis, voice warnings, and automated safety reports.

The solution aims to prevent mining accidents by detecting hazardous conditions before they become critical, alerting workers through voice notifications, and providing supervisors with actionable insights through an intelligent dashboard.

## 2. Goals

- **Primary Goal**: Reduce mining accidents and fatalities by providing real-time environmental monitoring and predictive early warning alerts
- **Secondary Goals**:
  - Enable hands-free safety alerts through voice notifications
  - Provide supervisors with comprehensive worker safety monitoring
  - Generate automated safety reports and near-miss analysis
  - Detect worker falls and potential fainting incidents
  - Predict ventilation failures and oxygen deficiency risks using trend analysis

## 3. Target Users

### 3.1 Primary Users
- **Underground Coal Miners**: Workers wearing the smart helmet who receive real-time voice alerts and safety warnings
- **Mine Supervisors/Safety Officers**: Personnel monitoring multiple workers through the dashboard and responding to alerts

### 3.2 Secondary Users
- **Mine Management**: Reviewing shift-end reports, safety analytics, and compliance data
- **Safety Auditors**: Analyzing historical data for safety compliance and incident investigation

## 4. Functional Requirements

### FR-1: Real-Time Environmental Monitoring
- **FR-1.1**: System shall continuously monitor methane (CH4) levels in ppm
- **FR-1.2**: System shall continuously monitor carbon monoxide (CO) levels in ppm
- **FR-1.3**: System shall continuously monitor ambient temperature in °C
- **FR-1.4**: System shall continuously monitor humidity percentage
- **FR-1.5**: System shall calculate oxygen deficiency risk based on sensor readings
- **FR-1.6**: System shall sample sensor data at minimum 1Hz frequency
- **FR-1.7**: System shall timestamp all sensor readings with millisecond precision

### FR-2: Fall and Fainting Detection
- **FR-2.1**: System shall use MPU6050 accelerometer/gyroscope to detect sudden falls
- **FR-2.2**: System shall detect prolonged immobility indicating potential fainting
- **FR-2.3**: System shall distinguish between normal movements and emergency situations
- **FR-2.4**: System shall trigger immediate alerts upon fall detection
- **FR-2.5**: System shall log worker position/orientation data

### FR-3: Predictive Early Warning System
- **FR-3.1**: System shall analyze sensor data trends over time (not just threshold-based)
- **FR-3.2**: System shall predict ventilation failure risk based on gas accumulation patterns
- **FR-3.3**: System shall predict oxygen deficiency risk before critical levels
- **FR-3.4**: System shall provide early warnings 30-60 seconds before threshold breach
- **FR-3.5**: System shall assign confidence scores to predictions (0-100%)
- **FR-3.6**: System shall learn from historical patterns to improve prediction accuracy

### FR-4: Alert and Notification System
- **FR-4.1**: System shall provide voice alerts through helmet-mounted speaker
- **FR-4.2**: System shall support multiple alert levels: Info, Warning, Critical, Emergency
- **FR-4.3**: System shall deliver alerts in local language (Hindi/English configurable)
- **FR-4.4**: System shall provide hands-free operation (no manual interaction required)
- **FR-4.5**: System shall send visual alerts to dashboard simultaneously
- **FR-4.6**: System shall repeat critical alerts until acknowledged or condition resolves

### FR-5: Data Transmission
- **FR-5.1**: System shall transmit sensor data via Bluetooth to nearby mobile device
- **FR-5.2**: System shall support WiFi transmission to laptop/server dashboard
- **FR-5.3**: System shall buffer data locally when connection is lost
- **FR-5.4**: System shall auto-reconnect and sync buffered data when connection restores
- **FR-5.5**: System shall support multiple helmet connections to single dashboard

### FR-6: Dashboard and Monitoring Interface
- **FR-6.1**: Dashboard shall display real-time data from all connected helmets
- **FR-6.2**: Dashboard shall show worker-level monitoring with individual status indicators
- **FR-6.3**: Dashboard shall visualize sensor trends using time-series graphs
- **FR-6.4**: Dashboard shall highlight workers in danger zones with color coding
- **FR-6.5**: Dashboard shall provide map/layout view showing worker locations (if available)
- **FR-6.6**: Dashboard shall display active alerts and alert history
- **FR-6.7**: Dashboard shall allow supervisors to acknowledge alerts

### FR-7: GenAI Explanations and Insights
- **FR-7.1**: System shall generate natural language explanations for alert events
- **FR-7.2**: System shall explain why an alert was triggered (e.g., "Methane rising rapidly near blast zone")
- **FR-7.3**: System shall provide recommended actions for each alert type
- **FR-7.4**: System shall summarize safety conditions in plain language
- **FR-7.5**: System shall answer supervisor queries about safety status

### FR-8: Automated Safety Reports
- **FR-8.1**: System shall generate shift-end safety reports automatically
- **FR-8.2**: Reports shall include: total alerts, near-miss incidents, environmental summary, worker exposure times
- **FR-8.3**: System shall identify and summarize near-miss events (alerts that didn't escalate)
- **FR-8.4**: System shall provide trend analysis comparing current shift to previous shifts
- **FR-8.5**: Reports shall be exportable in PDF format
- **FR-8.6**: System shall store historical reports for compliance and audit

### FR-9: History and Analytics
- **FR-9.1**: System shall store recent scan history for at least 7 days
- **FR-9.2**: System shall provide search and filter capabilities for historical data
- **FR-9.3**: System shall generate safety analytics: alert frequency, hotspot zones, worker risk scores
- **FR-9.4**: System shall identify patterns in incident data

### FR-10: Configuration and Calibration
- **FR-10.1**: System shall allow configuration of alert thresholds per gas type
- **FR-10.2**: System shall support sensor calibration procedures
- **FR-10.3**: System shall allow customization of voice alert messages
- **FR-10.4**: System shall support worker profile management (name, ID, shift)

## 5. Non-Functional Requirements

### NFR-1: Performance and Latency
- **NFR-1.1**: Sensor-to-dashboard latency shall be < 2 seconds under normal conditions
- **NFR-1.2**: Critical alerts shall be delivered within 500ms of detection
- **NFR-1.3**: Voice alerts shall play within 1 second of trigger event
- **NFR-1.4**: Dashboard shall update in real-time with < 1 second refresh rate
- **NFR-1.5**: Predictive models shall compute risk scores within 200ms

### NFR-2: Reliability and Availability
- **NFR-2.1**: System shall operate continuously for 8-12 hour shifts without restart
- **NFR-2.2**: Helmet battery shall last minimum 10 hours on single charge
- **NFR-2.3**: System shall have < 1% data loss rate during transmission
- **NFR-2.4**: System shall recover gracefully from sensor failures (use last known good value)
- **NFR-2.5**: Dashboard shall handle disconnection of individual helmets without crashing

### NFR-3: Offline Support
- **NFR-3.1**: Helmet shall operate independently when disconnected from dashboard
- **NFR-3.2**: Voice alerts shall function without network connectivity
- **NFR-3.3**: System shall buffer up to 1 hour of sensor data locally
- **NFR-3.4**: Fall detection shall work offline

### NFR-4: Scalability
- **NFR-4.1**: Single dashboard instance shall support monitoring 20-50 helmets simultaneously
- **NFR-4.2**: System architecture shall allow horizontal scaling for larger mines
- **NFR-4.3**: Database shall handle storage of sensor data from 50 helmets for 30 days

### NFR-5: Usability
- **NFR-5.1**: Dashboard interface shall be intuitive for non-technical supervisors
- **NFR-5.2**: Voice alerts shall be clear and understandable in noisy mining environments
- **NFR-5.3**: System setup shall require < 5 minutes per helmet
- **NFR-5.4**: Dashboard shall work on laptop and mobile devices (responsive design)
- **NFR-5.5**: System shall provide visual indicators for colorblind users

### NFR-6: Security and Privacy
- **NFR-6.1**: Sensor data transmission shall use encrypted protocols
- **NFR-6.2**: Dashboard access shall require authentication
- **NFR-6.3**: Worker data shall be anonymized in exported reports (GDPR-like compliance)
- **NFR-6.4**: System shall log all configuration changes with user attribution

### NFR-7: Maintainability
- **NFR-7.1**: Sensor modules shall be replaceable without specialized tools
- **NFR-7.2**: System shall provide diagnostic logs for troubleshooting
- **NFR-7.3**: Firmware updates shall be deployable over-the-air (OTA)
- **NFR-7.4**: Code shall be modular and well-documented for hackathon handoff

### NFR-8: Environmental Durability
- **NFR-8.1**: Helmet electronics shall be dust-resistant (IP54 or better)
- **NFR-8.2**: System shall operate in temperature range: 5°C to 45°C
- **NFR-8.3**: System shall operate in humidity range: 20% to 90%
- **NFR-8.4**: Components shall withstand minor impacts and vibrations

## 6. Assumptions

- **A-1**: Workers will wear the smart helmet throughout their shift
- **A-2**: Mine has basic WiFi/Bluetooth infrastructure or supervisors carry mobile devices
- **A-3**: Sensors are pre-calibrated or calibration data is available
- **A-4**: Workers understand basic safety protocols and alert meanings
- **A-5**: Supervisors have access to laptop or tablet for dashboard monitoring
- **A-6**: Mine layout data is available for location mapping (optional feature)
- **A-7**: Power supply (charging stations) is available at mine entrance
- **A-8**: GenAI API (e.g., OpenAI, Gemini) is accessible for natural language generation
- **A-9**: Historical mining safety data is available for training predictive models
- **A-10**: Hackathon timeline is 24-48 hours

## 7. Out of Scope (Hackathon Version)

The following features are excluded from the hackathon prototype but may be considered for future versions:

- **OS-1**: GPS-based precise location tracking underground (use zone-based location instead)
- **OS-2**: Two-way voice communication between workers and supervisors
- **OS-3**: Integration with existing mine management systems (ERP/SCADA)
- **OS-4**: Mobile app for workers to view their own safety data
- **OS-5**: Advanced ML model training pipeline (use pre-trained or simple models)
- **OS-6**: Multi-language support beyond Hindi/English
- **OS-7**: Biometric authentication for helmet assignment
- **OS-8**: Video streaming from helmet camera
- **OS-9**: Integration with emergency response systems (fire alarms, evacuation protocols)
- **OS-10**: Long-term health monitoring (cumulative gas exposure over months)
- **OS-11**: Blockchain-based immutable safety logs
- **OS-12**: Advanced analytics (predictive maintenance, worker fatigue detection)

## 8. Success Metrics

### 8.1 Technical Metrics
- **SM-1**: Sensor data accuracy: ±5% compared to calibrated reference instruments
- **SM-2**: Alert latency: < 2 seconds from detection to voice alert
- **SM-3**: Prediction accuracy: > 80% for ventilation failure and oxygen deficiency warnings
- **SM-4**: False positive rate: < 10% for critical alerts
- **SM-5**: System uptime: > 95% during 8-hour test shift
- **SM-6**: Data transmission success rate: > 98%

### 8.2 User Experience Metrics
- **SM-7**: Dashboard usability: Supervisors can identify critical alerts within 5 seconds
- **SM-8**: Voice alert clarity: > 90% comprehension rate in noisy environment (simulated test)
- **SM-9**: Setup time: < 5 minutes per helmet from unboxing to operational

### 8.3 Hackathon Demo Metrics
- **SM-10**: Successfully demonstrate all core features in 10-minute demo
- **SM-11**: Simulate at least 3 different emergency scenarios (gas leak, fall, ventilation failure)
- **SM-12**: Generate and present automated safety report
- **SM-13**: Show GenAI explanation for at least 2 alert types
- **SM-14**: Demonstrate multi-helmet monitoring (minimum 2 helmets)

### 8.4 Impact Metrics (Post-Deployment)
- **SM-15**: Reduction in near-miss incidents by 30% in pilot mine
- **SM-16**: Faster emergency response time (target: 50% reduction)
- **SM-17**: Worker satisfaction score: > 4/5 for helmet comfort and alert usefulness
- **SM-18**: Supervisor adoption rate: > 80% actively using dashboard

---

**Document Version**: 1.0  
**Last Updated**: February 14, 2026  
**Status**: for Bharat Hackathon
