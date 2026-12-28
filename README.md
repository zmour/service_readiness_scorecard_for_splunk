# Service Readiness Scorecard for Splunk

**Download:** [service_readiness_scorecard_for_splunk-1.0.0.tgz](https://github.com/zmour/service_readiness_scorecard_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Scores each service before an incident does: logs, metrics, alerts, dashboard, owner and runbook. Finds your services by itself.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: logs or metrics with the field `service.name`, as OpenTelemetry sends them
- The 3D chart needs Splunk Cloud Platform 10.1.2507 or Splunk Enterprise 10.2, or later

## Install

Install it on the search head where your alerts and dashboards are. Nothing to set. Run "RS Refresh - Services" to see the scores at once.

## What it writes

Cards, scores and history, in the KV store of the app.

## Limits

- The app finds an alert or a dashboard by the name of the service in its text.
- Detectors of Observability Cloud are not seen.

## Third-party content

three.js (MIT), see LICENSES/three.txt

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- rs_logs: index IN (main, app, kubernetes)
- rs_metrics: (index=metrics OR index=em_metrics)

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Gaps](.github/screenshots/2_gaps.png)

![Register](.github/screenshots/3_register.png)

![Guide](.github/screenshots/4_guide.png)
