# Introduction to EDR - [12-21-2026]

## What This Covers

An introduction to Endpoint Detection and Response (EDR), why it is needed even when antivirus is already in place, and a hands-on look at an EDR dashboard.

## Key Concepts

* How an EDR works compared to signature-based antivirus by monitoring endpoint activity and sending reports to a SOC analyst.
* EDR telemetry collected through an agent (or sensor) on the endpoint.
* Behavior-based and anomaly-based detection used in EDR tools.
* Analyst response actions available through an EDR, including quarantining or isolating a system and taking remote access to the endpoint.

## Commands/Tools Used

* `TryHackMe` EDR dashboard: hands-on review of how collected endpoint data is presented to analysts.

## What I Learned

I learned how an EDR differs from traditional antivirus and why it is still needed alongside it. While traditional antivirus relies on signature-based detection, an EDR uses an agent or sensor to monitor endpoint activity and send telemetry and reports to the SOC analyst. Using the dashboard, I saw how that collected data is displayed so an analyst can respond by quarantining or isolating a system or taking remote access to the endpoint.
