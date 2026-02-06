# Underground Progress Data Entry System Blueprint

## 1) Scope and objective
This system captures daily underground progress and machine utilization for five equipment categories:

1. Loaders
2. Dump Trucks
3. Face Rigs
4. Long-hole Rigs
5. Locomotives

Primary goals:
- Record production progress per shift and heading.
- Track equipment utilization, downtime, and productivity.
- Provide reliable daily/weekly reports for supervisors and planning teams.

---

## 2) Operating model (recommended)
- **Data entry frequency:** per shift (or near real-time during shift).
- **Data entry owners:** shift supervisors/foremen or dispatch operators.
- **Approval flow:**
  1. Operator/dispatcher enters records.
  2. Shift supervisor reviews and submits.
  3. Mine planner validates daily totals.

---

## 3) Core entities and required fields

### A. Shift Log (`shift_log`)
One record per site-area-shift combination.

Required fields:
- `log_id` (UUID)
- `date`
- `shift` (Day/Night)
- `level`
- `area_or_heading`
- `supervisor_name`
- `status` (Draft/Submitted/Approved)
- `comments`
- `created_at`, `updated_at`

### B. Equipment Master (`equipment_master`)
Static registry for all machines.

Required fields:
- `equipment_id` (UUID)
- `equipment_code` (unique asset code)
- `equipment_type` (Loader, Dump Truck, Face Rig, Long-hole Rig, Locomotive)
- `model`
- `capacity` (tons, m3, or machine-specific unit)
- `commissioned_date`
- `active` (true/false)

### C. Equipment Shift Activity (`equipment_shift_activity`)
Operational usage per machine per shift.

Required fields:
- `activity_id` (UUID)
- `log_id` (FK -> shift_log)
- `equipment_id` (FK -> equipment_master)
- `operator_name`
- `start_meter` (hours or km)
- `end_meter`
- `operating_hours`
- `standby_hours`
- `breakdown_hours`
- `downtime_reason_code`
- `fuel_or_power_consumption` (optional)

Validation:
- `end_meter >= start_meter`
- `operating_hours + standby_hours + breakdown_hours <= shift_length`

### D. Production Entry (`production_entry`)
Shift production progress tied to heading and machine.

Required fields:
- `production_id` (UUID)
- `log_id` (FK -> shift_log)
- `equipment_id` (FK -> equipment_master, optional for non-equipment entries)
- `activity_type` (Mucking, Hauling, Face Drilling, Long-hole Drilling, Haulage)
- `heading`
- `ore_or_waste` (Ore/Waste)
- `quantity`
- `unit` (tons, m3, meters drilled, trips)
- `cycle_count` (optional)
- `start_time`
- `end_time`

### E. Delay / Incident Register (`delay_incident`)
Captures interruptions for root-cause analysis.

Required fields:
- `incident_id` (UUID)
- `log_id` (FK -> shift_log)
- `equipment_id` (nullable)
- `incident_type` (Mechanical, Electrical, Ventilation, Ground Condition, Traffic, Other)
- `start_time`
- `end_time`
- `duration_minutes`
- `description`
- `action_taken`

---

## 4) Machine-specific KPIs

### Loaders
- Tons/m3 mucked per shift
- Bucket cycles
- Loader utilization %
- Delay minutes by reason

### Dump Trucks
- Trips per shift
- Tons hauled per shift
- Average cycle time
- Queue/idle time

### Face Rigs
- Meters drilled at face
- Holes completed
- Drill rate (m/hr)
- Setup vs drilling time

### Long-hole Rigs
- Long-hole meters drilled
- Hole count
- Accuracy/rework (optional)
- Availability %

### Locomotives
- Trips completed
- Cars moved / tons moved
- Travel time and waiting time
- Availability %

---

## 5) Data quality rules (minimum)
1. Mandatory fields cannot be null for submitted logs.
2. Duplicate prevention key: `(date, shift, heading, equipment_id, activity_type)`.
3. Shift totals must reconcile:
   - Sum of activity durations <= shift duration.
   - Production totals by heading must match dispatch summary.
4. Downtime reason is required when `breakdown_hours > 0`.

---

## 6) Reporting outputs

### Daily report
- Production by heading (ore/waste)
- Equipment utilization by machine type
- Top downtime reasons
- Shift comments and blockers

### Weekly report
- Trend of tons/meters by section
- Machine availability/utilization trend
- Planned vs actual progress variance

---

## 7) Recommended implementation phases

### Phase 1 (MVP: 2-3 weeks)
- Build forms for shift log, equipment activity, production entry.
- Add validation and supervisor approval workflow.
- Generate daily summary dashboard.

### Phase 2 (2-4 weeks)
- Add delay/incident analytics.
- Add weekly trend dashboard.
- Add export to CSV/Excel and audit trail.

### Phase 3 (optional)
- Integrate telemetry/IoT (meters, fuel, runtime).
- Alerts for abnormal downtime and low productivity.

---

## 8) Example data dictionary (condensed)

| Field | Type | Example | Notes |
|---|---|---|---|
| date | date | 2026-02-06 | Shift date |
| shift | enum | Night | Day/Night |
| equipment_type | enum | Dump Truck | One of 5 types |
| quantity | decimal(12,2) | 356.50 | Production quantity |
| unit | enum | tons | tons/m3/meters/trips |
| operating_hours | decimal(5,2) | 6.50 | Per shift |
| breakdown_hours | decimal(5,2) | 1.00 | Per shift |

---

## 9) Immediate next step
Use this blueprint to finalize:
- exact shift length,
- standardized downtime reason codes,
- which KPI units are official for each machine type.

Once finalized, the same structure can be converted directly into a database schema + data entry forms.
