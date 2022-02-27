# Test Page
## This is the test page for GCP
## IAM
## Network
## CLI Commands
1. Compute
```bash
gcloud compute instances create vm-prevm --preemptible --zone us-central1-a

# List Preemptible vm's
gcloud compute instances list --filter="PREEMPTIBLE:true"
```
2. 