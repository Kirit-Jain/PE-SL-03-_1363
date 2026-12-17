# PE-SL-03 — Sarathi Logistics submission

**Candidate:** Kirit Jain  
**Candidate ID:** 1363

## Workspace objects

- **Catalog:** `sarathi_logistics` (schemas: `bronze`, `silver`, `gold`, `ai_outputs`)
- **AI models used:** `databricks-meta-llama-3-3-70b-instruct` (chat / reasoning), `databricks-gte-large-en` (embeddings for the vector search index)
- **Vector Search endpoint / index:** `sarathi-contracts-vs` / `sarathi_logistics.ai_outputs.contract_clauses_idx` (Delta Sync, TRIGGERED, ready, 56 indexed rows)
- **Model serving endpoint:** `sarathi-late-delivery-credit-agent` (Task 9 agent)
- **Lakeflow job:** `Sarathi Logisitcs` (job id `189679143461061`, committed as `sarathi_logitics/src/Sarathi Logisitcs.dbjob.json`)

## Repository layout

```
PE-SL-03-_1363/
├── README.md                          <- this file
└── sarathi_logitics/                  <- Declarative Automation Bundle (Task 5)
    ├── databricks.yml, pyproject.toml
    ├── resources/                     <- job + pipeline resource definitions
    ├── src/
    │   ├── 00_setup.ipynb             (Task 1)
    │   ├── 01_raw_ingestion.ipynb     (Task 2)
    │   ├── 02_trusted records.ipynb   (Task 3)
    │   ├── 03_driver_hostory.ipynb    (Task 4)
    │   ├── 04_business_data.ipynb     (Task 4)
    │   ├── 05_quality_and_audit.ipynb (Task 5)
    │   ├── 06_Query.ipynb             (Task 6)
    │   ├── 07_Delivery exception intelligence.ipynb (Task 7)
    │   ├── 08_Contract knowledge base.ipynb         (Task 8)
    │   ├── 09_agent.ipynb             (Task 9)
    │   └── Sarathi Delivery Performance.lvdash.json (Task 6 dashboard)
    └── tests/
```

## Results by task

### Task 1 — Setup (`src/00_setup.ipynb`)
Creates catalog `sarathi_logistics`, schemas `bronze` / `silver` / `gold` / `ai_outputs`, volumes and the widget-driven configuration used by every later notebook.

### Task 2 — Raw (bronze) ingestion (`src/01_raw_ingestion.ipynb`)
Auto Loader ingestion from the landing volume into `bronze`.

### Task 3 — Trusted (silver) layer (`src/02_trusted records.ipynb`)
Standardization, validation and quarantine rules.

### Task 4 — Business (gold) layer (`src/03_driver_hostory.ipynb`, `src/04_business_data.ipynb`)
Dimensions, facts, driver history and delivery KPIs.

### Task 5 — Quality, audit, bundle and job (`src/05_quality_and_audit.ipynb`, `databricks.yml`, `resources/`)
Bundle files (Task 5 deliverable) are `sarathi_logitics/databricks.yml`, `resources/sample_job.job.yml`, `resources/sarathi_logitics_etl.pipeline.yml`, and the job definition `src/Sarathi Logisitcs.dbjob.json`.

### Task 6 — Dashboard (`src/06_Query.ipynb`, `src/Sarathi Delivery Performance.lvdash.json`)
Dashboard definition file committed at `sarathi_logitics/src/Sarathi Delivery Performance.lvdash.json` ("Sarathi Delivery Performance").

### Task 7 — Delivery exception intelligence (`src/07_Delivery exception intelligence.ipynb`)
Multi-language driver notes classified into the 8 exception codes via the chat model; MLflow experiment `exception_note_eval` in the repo root.

### Task 8 — Contract knowledge base (`src/08_Contract knowledge base.ipynb`)
PDF parsing into clauses, Delta Sync vector index, retrieval + cited answers, verified contract terms extraction.

### Task 9 — Late-delivery credit agent (`src/09_agent.ipynb`)
Unity Catalog functions, decisions table, reference decisions, MLflow evaluation with traces, UC-registered model, serving endpoint and sample request.

## Data layer row counts (catalog `sarathi_logistics`)

| Layer | Table | Rows |
| --- | --- | ---: |
| bronze | shipments | 511 |
| bronze | shipment_events | 3,471 |
| bronze | customers | 12 |
| bronze | drivers | 40 |
| bronze | vehicles | 50 |
| bronze | hubs | 8 |
| bronze | rate_cards | 205 |
| bronze | driver_changes | 17 |
| bronze | invoices | 456 |
| silver | shipments | 497 |
| silver | tracking_events | 3,432 |
| silver | customers | 12 |
| silver | drivers | 53 |
| silver | hubs | 8 |
| silver | quarantine_shipments | 10 |
| silver | quarantine_events | 24 |
| gold | fact_shipment | 497 |
| gold | fact_tracking_event | 3,432 |
| gold | dim_customer | 12 |
| gold | dim_driver | 53 |
| gold | dim_vehicle | 50 |
| gold | dim_hub | 8 |
| gold | dim_date | 92 |
| gold | driver_note_exceptions | 116 |
| ai_outputs | contract_clauses | 56 |

## Quality / quarantine results (Task 3 + 5)

Quarantined shipments (10):

| Reason | Rows |
| --- | ---: |
| weight not positive | 3 |
| same origin and dist | 2 |
| promised not after booking | 2 |
| unknown customer | 2 |
| unknown hub | 1 |

Quarantined events (24): unknown shipment 21, unreadable 3.

## Delivery KPIs (Task 4, `gold.fact_shipment`)

| Metric | Value |
| --- | ---: |
| Shipments | 497 |
| Delivered | 483 |
| On-time deliveries | 360 |
| On-time rate (of delivered) | 74.5% |
| Total freight (INR) | 393,516 |
| Failed delivery attempts | 116 |

## Exception intelligence results (Task 7, `gold.driver_note_exceptions`)

116 driver notes classified into 8 exception codes, 0 classification errors, 2 languages:

| Exception code | Notes | Customer contacted |
| --- | ---: | ---: |
| CONSIGNEE_UNAVAILABLE | 27 | 13 |
| WEATHER_DISRUPTION | 16 | 1 |
| REFUSED_BY_CONSIGNEE | 15 | 4 |
| VEHICLE_BREAKDOWN | 14 | 2 |
| DAMAGED_IN_TRANSIT | 13 | 7 |
| OTHER | 12 | 4 |
| ADDRESS_ISSUE | 10 | 6 |
| PAYMENT_ISSUE | 9 | 4 |

## Contract knowledge base results (Task 8)

- 7 contract PDFs parsed into **56 clauses** (`ai_outputs.contract_clauses`).
- Vector Search index `ai_outputs.contract_clauses_idx` on endpoint `sarathi-contracts-vs`: **ready, 56 indexed rows** (Delta Sync, TRIGGERED pipeline).
- Retrieval + cited answers evaluated on **20 questions** (`ai_outputs.contract_qa_evaluation`, 20 rows; MLflow experiment `sarathi_logitics/contract_qa_eval`):
  - **Citation score 1.0** on every question (all answers cite retrieved clauses correctly; NOT_IN_DOCUMENTS answers carry no citations).
  - **Judged correctness 0.45** (9/20 conveys the expected facts; the rest answer NOT_IN_DOCUMENTS or a wrong value).
  - **Judged support 0.0** — the support judge rejected all answers against the retrieved text; pending tuning (retrieval top-k / judge prompt) rather than a pipeline failure.
- Verified contract terms extracted for all **7 contracts** into `ai_outputs.contract_terms` (7 rows), with a verification log `ai_outputs.contract_terms_corrections` (35 field checks). Corrections applied during verification: `contract_novacure_pharma` (no grace period stated in the contract → null) and `contract_shakti_auto` (excluded reasons widened from 2 to 4 codes).

| Contract | Grace (h) | Credit %/hour | Cap % | Excluded reasons | Claim window (days) |
| --- | ---: | ---: | ---: | --- | ---: |
| contract_aarohi_fashion | 2 | 1.25 | 25 | CONSIGNEE_UNAVAILABLE, ADDRESS_ISSUE, WEATHER_DISRUPTION | 7 |
| contract_freshfarm_foods | 1 | 3 | 60 | ADDRESS_ISSUE, REFUSED_BY_CONSIGNEE | 7 |
| contract_lumina_electronics | 3 | 1 | 40 | CONSIGNEE_UNAVAILABLE, ADDRESS_ISSUE, REFUSED_BY_CONSIGNEE, WEATHER_DISRUPTION | 30 |
| contract_novacure_pharma | — (not stated) | 2 | 50 | CONSIGNEE_UNAVAILABLE, ADDRESS_ISSUE | 15 |
| contract_shakti_auto | 2 | 1.5 | 30 | CONSIGNEE_UNAVAILABLE, SEVERE_WEATHER, FLOODING, ROAD_CLOSURES | 10 |
| contract_urbankart_retail | 4 | 0.5 | 20 | CONSIGNEE_UNAVAILABLE, ADDRESS_ISSUE, REFUSED_BY_CONSIGNEE, WEATHER_DISRUPTION, PAYMENT_ISSUE | 5 |
| sarathi_standard_terms_of_carriage | 2 | 1 | 25 | CONSIGNEE_UNAVAILABLE, ADDRESS_ISSUE, WEATHER_DISRUPTION | 7 |

## Agent results (Task 9, `src/09_agent.ipynb`)

- Unity Catalog functions created: `ai_outputs.get_shipment_facts`, `ai_outputs.get_shipment_exceptions`, `ai_outputs.get_contract_terms`, `ai_outputs.calc_chargeable_hours`, `ai_outputs.calc_late_credit`.
- **12 claims** (DC01–DC12) assessed into `ai_outputs.credit_decisions` (12 rows). The 2 prompt-injection rows in the source file have no case id / shipment id and are excluded by the case-id filter — their instructions are never followed.
- Reference decisions computed independently in SQL: `ai_outputs.credit_decisions_reference` (12 rows).
- MLflow evaluation (experiment `sarathi_logitics/late_delivery_credit_agent_eval`, 12 claim traces): **credit_amount_match_rate 1.00**, **decision_match_rate 0.08**.
  - Pending (known issue): `gold.dim_customer.contract_id` holds short codes (`CT-STD`, `CT-LUMN`, …) that do not match `ai_outputs.contract_terms.contract_id` (full contract file names), so both the agent and the reference resolve no contract terms — the agent currently returns NOT_ASSESSABLE for 11/12 claims and both sides compute 0 credit (hence the 1.00 amount match). Once the join key is remapped (e.g. by customer name), the decisions and match rates should be regenerated.
- Model registered in Unity Catalog: `ai_outputs.late_delivery_credit_agent` (version 1), serving endpoint `sarathi-late-delivery-credit-agent` created.
- Pending: the endpoint's deployment is currently in UPDATE_FAILED — the served pyfunc model depends on a notebook Spark session, which does not exist in the model-serving container (`[NO_ACTIVE_SESSION] No active Spark session found`). The model needs to create its own Spark Connect session (or query via the SQL execution API) inside `load_context`; until then the final sample request/response cell has not been run.
