# Google Cloud API Access Request

Project: CEHD Computer Vision (early childhood classroom video).
Prepared by: Abhinav Kumar, Research Assistant, CEHD.
Based on: the proposed technical approach deck and the RA job description.

Principle: request broad access up front. It is cheaper to enable an API and not use it than to wait on approvals mid-project.

---

## 1. Must have: AI and video

| API | Service ID | Why we need it |
| --- | --- | --- |
| Vertex AI API (Gemini Enterprise Agent Platform) | `aiplatform.googleapis.com` | Gemini on clips, Vertex AI Pipelines, Workbench, training jobs, batch prediction, model registry, Model Garden. |
| Cloud Video Intelligence API | `videointelligence.googleapis.com` | Zero-shot person detection and tracking baseline. |
| Notebooks API | `notebooks.googleapis.com` | Vertex AI Workbench notebooks. |

## 2. Must have: storage, data and transfer

| API | Service ID | Why we need it |
| --- | --- | --- |
| Cloud Storage API | `storage.googleapis.com` | Raw, processed and output buckets; per-partner upload buckets. |
| Storage Transfer Service API | `storagetransfer.googleapis.com` | Moving video from partner institutions. |
| BigQuery API | `bigquery.googleapis.com` | Episode tables and classroom-day summaries. |
| BigQuery Storage API | `bigquerystorage.googleapis.com` | Fast reads of BigQuery tables from Python. |

## 3. Must have: compute and containers

| API | Service ID | Why we need it |
| --- | --- | --- |
| Compute Engine API | `compute.googleapis.com` | GPU machines for YOLO, ByteTrack and fine-tuning; also a dependency of Vertex AI. |
| Cloud Run Admin API | `run.googleapis.com` | Jobs that standardize video, split clips and sample frames. |
| Artifact Registry API | `artifactregistry.googleapis.com` | Storing container images for Cloud Run and Pipelines. |
| Cloud Build API | `cloudbuild.googleapis.com` | Building those container images. |

## 4. Must have: security and governance

Much of this is configured by University IT.

| API | Service ID | Why we need it |
| --- | --- | --- |
| Identity and Access Management (IAM) API | `iam.googleapis.com` | Group-based, least-privilege roles. |
| IAM Service Account Credentials API | `iamcredentials.googleapis.com` | Service account impersonation, so no downloadable keys. |
| Cloud Resource Manager API | `cloudresourcemanager.googleapis.com` | Project management. |
| Service Usage API | `serviceusage.googleapis.com` | Enabling and disabling APIs. |
| Cloud Logging API | `logging.googleapis.com` | Audit logs, including data-access logs. |
| Cloud Monitoring API | `monitoring.googleapis.com` | Alerts and dashboards. |
| Access Context Manager API | `accesscontextmanager.googleapis.com` | VPC Service Controls perimeter (organization level). |
| Cloud Key Management Service (KMS) API | `cloudkms.googleapis.com` | Customer-managed encryption keys (CMEK) for buckets and BigQuery. |
| Secret Manager API | `secretmanager.googleapis.com` | Partner credentials and tokens. |
| Cloud DNS API | `dns.googleapis.com` | Private Google access from inside the perimeter. |
| Identity-Aware Proxy (IAP) API | `iap.googleapis.com` | SSH into GPU machines and reach CVAT without public IPs. |

## 5. Good to have: cheap to enable now

| API | Service ID | Possible use |
| --- | --- | --- |
| Speech-to-Text API | `speech.googleapis.com` | Talking vs silent proximity; Thai audio. |
| Cloud Translation API | `translate.googleapis.com` | Thai transcripts and metadata. |
| Cloud Vision API | `vision.googleapis.com` | Frame-level analysis; face blurring for any exports. |
| Transcoder API | `transcoder.googleapis.com` | Managed video standardization if OpenCV/ffmpeg is slow. |
| Sensitive Data Protection (DLP) API | `dlp.googleapis.com` | Scanning file names and metadata for personal information. |
| Pub/Sub API | `pubsub.googleapis.com` | Event messaging when new partner batches land. |
| Eventarc API | `eventarc.googleapis.com` | Triggering processing on upload. |
| Cloud Scheduler API | `cloudscheduler.googleapis.com` | Scheduled jobs. |
| Workflows API | `workflows.googleapis.com` | Lightweight orchestration. |
| Batch API | `batch.googleapis.com` | Large GPU batch runs over the full archive. |
| Cloud SQL Admin API | `sqladmin.googleapis.com` | Managed database for a self-hosted CVAT. |
| Cloud Asset API | `cloudasset.googleapis.com` | Inventory of data and resources for IRB and DUA audits. |
| Dataplex API | `dataplex.googleapis.com` | Data catalog and governance. |
| Cloud Billing Budget API | `billingbudgets.googleapis.com` | Budgets and alerts; with a billing export to BigQuery for cost per video-hour. |

---

## 6. Non-API items to raise

- [ ] **GPU quota** in our region (for example L4, T4 or A100). New projects often start at zero, and approval can take days.
- [ ] **Gemini quota or reserved capacity** for batch runs on clips.
- [ ] **Gemini data handling**:
  - Confirm prompts and video are not retained or cached.
  - Ask about the abuse-monitoring exemption.
  - Check both against the data use agreement.
- [ ] **Region**: one US region that offers Gemini, Video Intelligence (limited processing locations) and GPUs.
- [ ] **VPC Service Controls**:
  - Confirm every API above can sit inside the perimeter.
  - Decide how partners upload from outside it (bridge or ingress rules).
- [ ] **Model Garden**: whether we can use open models (for example SAM or Grounding DINO), and who accepts their licence terms.
- [ ] **My access level**: which IAM roles I get (Owner, Editor or specific admin roles), and who approves changes.
- [ ] **Thailand transfers**: who signs off on moving Thai video across the border under Thailand's data protection law (PDPA).

---

## 7. Enable command

Once approved, everything in sections 1 to 4 can be enabled in one step:

```bash
gcloud services enable \
  aiplatform.googleapis.com videointelligence.googleapis.com notebooks.googleapis.com \
  storage.googleapis.com storagetransfer.googleapis.com bigquery.googleapis.com bigquerystorage.googleapis.com \
  compute.googleapis.com run.googleapis.com artifactregistry.googleapis.com cloudbuild.googleapis.com \
  iam.googleapis.com iamcredentials.googleapis.com cloudresourcemanager.googleapis.com serviceusage.googleapis.com \
  logging.googleapis.com monitoring.googleapis.com accesscontextmanager.googleapis.com cloudkms.googleapis.com \
  secretmanager.googleapis.com dns.googleapis.com iap.googleapis.com \
  --project=PROJECT_ID
```
