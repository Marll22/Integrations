# Fracttal One — Product Overview & Architecture

**Target @Marll22 Repository:** `Marll22/Integrations`
**Category:** AI-Powered Cloud CMMS / EAM with Native IIoT (FracttalX)
**Primary Industries:** Facilities, Energy/Renewables, Manufacturing, Food & Beverage, Fleet, Healthcare (60+ countries, strong LATAM/Europe/Global footprint)

## 1. Core Architecture & Data Model
Fracttal One combines a modern multi-lingual SaaS CMMS with **Fracttal Sense / Fracttal IoT** (native industrial sensor/MQTT/API telemetry ingestion), **Fracttal Hub** (automation/webhooks/WhatsApp/ERP connectors), and **Fracttal AI**.

### Primary Entities (verified from `apis.io/providers/fracttal/`)
- **Assets (`Activos`):** Hierarchical Equipment, Locations, Tools, and Fleet assets with QR/NFC tags, criticality, and IoT sensor bindings.
- **Work Orders & Plans (`OTs` / Maintenance Plans):** Unplanned/corrective WOs, preventive task plans, checklists, downtime, labor, and third-party/contractor execution.
- **Warehouses & Inventory (`Almacenes`):** Multi-warehouse spare parts, stock movements, purchase requests, and suppliers.
- **Company & Human Resources (`Compañía`):** Sites, cost centers, technicians, shifts, and hourly rates.
- **IoT & Hub Automations:** Native IoT portal (`Fracttal IoT`) ingesting meter/condition readings and triggering automated alerts/work orders + WhatsApp/webhook notifications via Fracttal HUB.

## 2. Standout Differentiators for Nuvolo Bot to Study
1. **123 Indexed API Contracts across 15 Domain APIs:** Broad, cleanly segmented REST API surface covering Assets, Warehouses, Work Orders, Company, Maintenance, and AI.
2. **First-Class IoT Portal + Fracttal HUB:** Built-in low-code automation hub supporting WhatsApp WO notifications, webhooks, and industrial IoT sensor ingestion without middleware.
3. **Global Multi-Language Design:** Seamless multi-language UX/API support across 60+ countries.

## Verified Sources
- https://apis.io/providers/fracttal/
- https://help.fracttal.com/hc/en-us/articles/29437332006413-Fracttal-Iot-Documentation
- https://help.fracttal.com/hc/en-us/articles/38479875161357-Fracttal-HUB-WhatsApp-notification-setup-when-assigning-OTs