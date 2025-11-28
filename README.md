# Open Urban Apps – An App Store for municipal use cases on CivitasCore

> Early design & discussion repo for an App Store module on top of the [CivitasCore](https://www.civitasconnect.digital/civitas-core/) urban data platform.

---

## Overview

Open Urban Apps explores how municipalities can **install and adapt proven digital use cases with just a few clicks** instead of rebuilding them from scratch in every project.

The idea: an **App Store module for CivitasCore** that makes selected municipal use cases reusable as “apps”. Each app describes:

- which **data spaces** (DataSpaces / DataSets) it needs,
- which **roles & permissions** are required,
- which **integrations** with CivitasCore components are necessary  
  (e.g. FROST, GeoServer, Superset, API gateway, Keycloak),

all via a **declarative JSON definition** that the platform can read and install.

This repository currently contains **early drafts, sketches and discussions**. The actual implementation is intended to live in the official CivitasCore GitLab space.

We have submitted this concept as an application to the **[Prototype Fund](https://prototypefund.de/)** in Germany.

---

## Early UI Sketch

![Early UI Sketch](wireframe.png)


---

## Team
* Ewa Flis (@flisowna)
* Daniel Spaude (@spaudanjo)

---

## Link to early alignment gitlab issue with Civitas Core Team

[Link to early alignment](https://gitlab.com/civitas-connect/civitas-core/civitas-core-v2/civitas-core-platform/-/issues/662#note_2922577213)

---


## Motivation

Many cities face similar challenges:

- heat preparedness and environmental monitoring for vulnerable groups,
- air quality measurements at schools,
- traffic & parking management in inner cities,
- sensor-based monitoring of water levels, noise or energy consumption.

In practice, good digital solutions often arise as **one-off projects**:

- highly dependent on specific vendors or individuals,
- with **custom integration code**, scripts and dashboards,
- and **little real reusability** for other municipalities.

At the same time, **smaller municipalities** in particular lack time and technical staff to adapt existing open-source stacks or to reproduce complex integration work.

CivitasCore already provides a strong, open, cloud-native platform for urban data.  
Open Urban Apps aims to add:

> a thin, declarative layer for **installable, reusable, and adaptable municipal apps** on top of CivitasCore.

---

## Concept in a nutshell

- **App definition as JSON**  
  Each app is described by a JSON file (validated against a schema) that defines:
  - required DataSpaces / DataSets,
  - roles & assignments,
  - integrations with CivitasCore components (FROST, GeoServer, Superset, API gateway, …),
  - optional metadata and documentation links.

- **Apps as templates – not black boxes**  
  Apps are intended as **adaptable templates** rather than fixed “one-size-fits-all” packages:
  - municipalities can inspect and change the JSON,
  - underlying dashboards, queries or styles remain transparent and modifiable,
  - the installation engine focuses on repeatable infrastructure & integration steps.

- **App index as Git-based catalog**  
  - Each app lives in its own Git repository (code + JSON + docs).
  - A curated **App Index** (Git repo) references vetted apps.
  - The App Store UI reads from the index and exposes apps in the CivitasCore frontend.

- **One-click (or few-clicks) installation**  
  In the long run, the goal is that an app can be:
  - discovered in the CivitasCore UI,
  - inspected (description, components, permissions),
  - configured (minimal parameters),
  - installed into a running CivitasCore instance **with one click**.

---

## How it fits into CivitasCore

The concept is closely aligned with the **CivitasCore v2 architecture**:

- **Platform**  
  CivitasCore provides:
  - user & role management via Keycloak,
  - IoT & sensor data via FROST and other connectors,
  - geospatial data via GeoServer / Masterportal,
  - dashboards via Superset (and optionally Grafana),
  - a React / Next.js-based data portal frontend,
  - and a Java backend for portal and data space management.

- **App Store module**  
  The App Store is planned as:

  - **Backend**: extension of the CivitasCore portal backend (Java / Spring Boot),
  - **Frontend**: additional section in the CivitasCore portal (Next.js / React / TypeScript),
  - **Integration**: a small installation engine that:
    - interprets app JSON,
    - calls CivitasCore APIs (e.g. to create DataSpaces, DataSets, roles),
    - configures integration with FROST, GeoServer, Superset and API gateway,
    - tracks versions and compatibility.

- **Use-case repositories**  
  Existing CivitasCore use cases (e.g. examples for weather data, parking sensors, environmental sensor networks) already follow the idea “one repo per use case”.  
  Open Urban Apps wants to **systematise this pattern** and make it first-class in the platform.

---

## Example app JSON (very early sketch)

> ⚠️ This is *not* a final schema – just a rough illustration of the idea.

```jsonc
{
  "id": "de.example.apps.env-airquality-schools",
  "version": "0.1.0",
  "title": "Air quality monitoring at schools",
  "description": "Collects NO2 & PM data from sensors near schools and visualises them in a dashboard.",
  "civitasCoreVersion": "2.x",

  "dataspaces": [
    {
      "id": "airquality-schools",
      "label": "Air quality – schools",
      "datasets": [
        {
          "id": "sensors",
          "template": "sta-timeseries",
          "persistence": "frost",
          "tags": ["airquality", "schools"]
        },
        {
          "id": "aggregated_daily",
          "template": "tabular-timeseries",
          "persistence": "postgres",
          "pipelines": ["aggregate_daily_pm25_no2"]
        }
      ]
    }
  ],

  "roles": [
    {
      "id": "airquality-viewer",
      "label": "Air quality viewer",
      "permissions": [
        { "dataset": "airquality-schools/aggregated_daily", "access": "read" }
      ]
    }
  ],

  "integrations": {
    "frost": {
      "things": [
        { "id": "school-sensor-*", "datasource": "sensor_import_feed" }
      ]
    },
    "superset": {
      "dashboards": [
        {
          "id": "airquality-schools-dashboard",
          "sourceDataset": "airquality-schools/aggregated_daily",
          "configFile": "dashboards/airquality_schools.json"
        }
      ]
    },
    "apiGateway": {
      "routes": [
        {
          "id": "api-airquality-schools",
          "target": "superset",
          "path": "/api/airquality-schools"
        }
      ]
    }
  },

  "parameters": {
    "school_ids": {
      "type": "list",
      "description": "School IDs to include in the dashboard"
    }
  }
}