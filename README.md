# Integration Observability Reference

Reference implementation of rule-based notifications (skipped executions,
SLA breaches, errors) and anomaly detection (seasonal baseline and isolation
forest) for scheduled integrations between legacy and modern systems.

## Why

Integration failures in legacy environments can silently interrupt critical
business processes while leaving operators with incomplete or delayed signals.
Consistent monitoring makes missed executions, SLA degradation, and failures
visible early, which can help reduce recovery time and increase confidence in 
cross-system data flow.

## How it works

- Synthetic data generator (no real or proprietary data)
- Rule engine: `skipped`, `sla_breach`, `error`
- Anomaly detection: robust z-score per integration and hour of day, and Isolation Forest using relative execution duration and hour of day.

## Application to Electric Utility Information Systems

Electric distribution utilities often rely on scheduled integrations between geographic information systems (GIS), asset management platforms, outage management systems (OMS), and operational reporting applications.
Missed executions, delayed processing, and integration errors may result in stale or incomplete information in downstream systems.
This reference implementation demonstrates a reusable monitoring pattern that can be adapted to such environments without requiring replacement of the underlying legacy platforms.
The examples use exclusively synthetic data and are intended to illustrate architectural principles rather than represent a production deployment at an electric utility.

## Run

```bash
pip install -r requirements.txt
python main.py
pytest
```

Running `main.py` also writes the generated notifications to
`notifications.csv`.

## Scope and Limitations

This project is an educational reference implementation, not a production-ready monitoring platform.
Notifications are generated as structured records and exported to CSV. Production deployments would require additional capabilities, including notification delivery, persistent configuration management, scheduling tolerance, deduplication, access controls, and incident-management integration.
The anomaly-detection examples demonstrate retrospective analysis using synthetic execution data. Production use would require validated historical baselines, evaluation on separate data, and calibration of false-positive rates.

## Notes

All code and data are generic and synthetic, developed independently. Parts of
this code were drafted with AI assistance and reviewed, tested, and adapted by
the author.

## Requirements 
Tested with Python 3.13.3

## License

MIT (see LICENSE)
