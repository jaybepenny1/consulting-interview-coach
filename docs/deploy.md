# Deploy your own copy to Google Cloud Run

You need a Google Cloud account with billing enabled, a Gemini API key and a Tavily API key. Keys go in Secret Manager only. Never put them in the repo, a screenshot or a chat.

**1. Make new keys.**
- Gemini: https://aistudio.google.com/apikey
- Tavily: https://app.tavily.com

**2. Create a Google Cloud project** at https://console.cloud.google.com and link a billing account. Then go to Billing -> Budgets & alerts and create a small budget with alerts (alerts notify you; they do not stop spending).

**3. Open Cloud Shell** (the `>_` icon, top right of the console). Run `git clone` on your copy of this repo, then `cd` into it.

**4. Turn on the services**
```bash
gcloud config set project YOUR_PROJECT_ID
gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com secretmanager.googleapis.com
```

**5. Store the keys in Secret Manager** (typing is hidden; nothing is saved in shell history)
```bash
read -s -p "Gemini key: " K; echo; printf %s "$K" | gcloud secrets create gemini-key --data-file=-; unset K
read -s -p "Tavily key: " K; echo; printf %s "$K" | gcloud secrets create tavily-key --data-file=-; unset K
PROJECT_ID=$(gcloud config get-value project)
PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:${PROJECT_NUMBER}-compute@developer.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```

**6. Deploy** (the first build takes a few minutes; say yes if asked to create a repository)
```bash
gcloud run deploy coach --source . --region us-central1 --allow-unauthenticated \
  --max-instances 1 --min-instances 0 --concurrency 10 --memory 2Gi --cpu 1 --timeout 300 \
  --set-secrets GOOGLE_API_KEY=gemini-key:latest,TAVILY_API_KEY=tavily-key:latest
```
It prints a `https://coach-....run.app` link. `--max-instances 1` keeps every visitor on one instance (chat state is kept in memory) and bounds cost.

**Usage limits.** Change them with environment variables, without editing code: `COACH_MAX_MESSAGES` (per visitor, default 30) and `COACH_GLOBAL_CAP` (per day overall, default 300). Example:
```bash
gcloud run services update coach --region us-central1 --update-env-vars COACH_GLOBAL_CAP=200
```

**Logs.** `gcloud run services logs read coach --region us-central1 --limit 50`. In Logs Explorer, filter `jsonPayload.event="injection_flag"` (also `ssrf_block`, `leak_blocked`, `cap_hit`, `gate_decision`) to see security events.

**Shut down when finished**
```bash
gcloud run services delete coach --region us-central1
```
Then delete both API keys.
