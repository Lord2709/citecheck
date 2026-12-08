# CiteCheck

**Does the paper you cite really say that?** CiteCheck reads the paper behind each citation in your draft and tells
you if it supports your sentence, contradicts it, or does not say either way. It shows the exact sentences that decided
the answer, so you can check our work. A second feature, Find papers, turns a short description of your topic into a
list of papers, each with the sentence that makes it relevant.

Team: Vyom (Product), Sakshaat (Engineering), Sahil (Data and Evaluation), Ritika (Users and Research), Hassan (Operations)

## What is in this folder

| File | What it is |
|---|---|
| `report.md`| The final report, using the five required sections. Figures are in `images/` |
| `slides.pdf` | The talk slides |
| `demo.mp4` | Recorded demo of the live site |
| `README.md` | This file |

Results behind the report are in `eval/results/` and the user evidence is in `evidence/`.

## Option 1: use the live site (easiest)

Open **https://citecheck-877770798089.us-east4.run.app**

1. Click **Sign in** and type your e-mail. We send you a code.
2. Type the code. You are in.
3. On **Check a draft**, paste a paragraph with its reference list (or upload a PDF that has real, selectable text; scanned PDFs do not work), then press **Check every citation**. Or press **Try an example**.
4. On **Find papers**, describe your topic and press **Find papers**.

The site runs on a Google Cloud free trial that ends on **January 25, 2027**. After that it goes offline unless someone
pays for hosting. If it is down, use Option 2 or 3.

## Option 2: run it on your own computer (no sign-in needed)

You need Python 3.11 and Node.js 20 (the versions we used). The first run downloads the models, so it needs internet.

Terminal 1, from the repo folder:

```bash
python -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .venv\Scripts\activate
pip install -r requirements.txt
export CITECHECK_AUTH=off          # Windows PowerShell: $env:CITECHECK_AUTH = "off"
uvicorn --factory api.main:create_app --port 8000
```

Terminal 2:

```bash
cd web
npm ci
npm run dev
```

Open **http://localhost:5173**. Your data is saved only on your computer, in `data/cache/`.

## Option 3: put it on Google Cloud (so anyone can use it)

This is how the live site runs. It is one Docker container on Google Cloud Run, with Supabase for sign-in and storage.
It uses about $110 a month of the $300 free-trial credit, and you are not charged if you never click "Upgrade".

**Before you start, get three things from Supabase** (free, about 15 minutes, step by step in `deploy/WEB.md`, part 1):
create a project at supabase.com, then note its **Project URL**, its **publishable key** (starts with `sb_publishable_`)
and its **database connection string** (the "Session pooler" one, changed to start with `postgresql+psycopg://`).
You also need a Google account with the free trial turned on (cloud.google.com/free).

Then open **Cloud Shell** in the Google Cloud console (the `>_` icon at the top right) and run these steps. Replace
`YOUR_PROJECT_ID` with the id of your Google Cloud project.

**Step 1. Set up the project.**

```bash
gcloud config set project YOUR_PROJECT_ID
gcloud config set run/region us-east4
gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com secretmanager.googleapis.com
```

**Step 2. Get the code and build the image** (about 6 minutes).

```bash
git clone https://github.com/Lord2709/citecheck.git && cd citecheck
cp Dockerfile.web Dockerfile
gcloud artifacts repositories create citecheck --repository-format=docker --location=us-east4
IMAGE=us-east4-docker.pkg.dev/YOUR_PROJECT_ID/citecheck/web:v1
gcloud builds submit --tag $IMAGE --timeout=3600
```

**Step 3. Save your secrets.** Paste the database connection string when asked. Nothing is shown on screen.

```bash
read -rsp "Paste DATABASE_URL: " V && printf '%s' "$V" | gcloud secrets create DATABASE_URL --data-file=- && unset V; echo
openssl rand -hex 32 | tr -d '\n' | gcloud secrets create CITECHECK_EXPORT_SALT --data-file=-
printf '%s' 'you@example.edu' | gcloud secrets create CITECHECK_ADMIN_EMAILS --data-file=-
gcloud iam service-accounts create citecheck-run --display-name="CiteCheck site"
SA=citecheck-run@YOUR_PROJECT_ID.iam.gserviceaccount.com
for s in DATABASE_URL CITECHECK_EXPORT_SALT CITECHECK_ADMIN_EMAILS; do
  gcloud secrets add-iam-policy-binding $s --member=serviceAccount:$SA --role=roles/secretmanager.secretAccessor --quiet
done
```

**Step 4. Deploy.** Fill in your Supabase Project URL, your publishable key and your e-mail. Do not add spaces.

```bash
gcloud run deploy citecheck --image $IMAGE --service-account $SA \
  --port 7860 --cpu 2 --memory 4Gi --no-cpu-throttling --cpu-boost \
  --min-instances 1 --max-instances 1 --timeout 300 --allow-unauthenticated \
  --set-env-vars SUPABASE_URL=YOUR_SUPABASE_URL,SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY,CITECHECK_MAILTO=you@example.edu \
  --set-secrets DATABASE_URL=DATABASE_URL:latest,CITECHECK_EXPORT_SALT=CITECHECK_EXPORT_SALT:latest,CITECHECK_ADMIN_EMAILS=CITECHECK_ADMIN_EMAILS:latest
```

When it finishes, it prints a **Service URL**. That is your site.

**Step 5. Let sign-in work on your site.** In Supabase, go to Authentication, then URL Configuration. Set **Site URL**
to your Service URL and add the same URL under **Redirect URLs**. In Authentication, then Email Templates, make the
"Magic Link" and "Confirm signup" e-mails show `{{ .Token }}` so people get a code (see `deploy/WEB.md`).

**Step 6. Check it.** Open the Service URL, sign in, and press **Try an example** on Check a draft.

To stop paying: `gcloud run services update citecheck --min-instances 0`, or delete the site with
`gcloud run services delete citecheck --region us-east4`. Full details, updates and fixes for common problems are in
`deploy/GCP.md`.

## Known limits

CiteCheck reads the abstract (and the free full text when there is one). It misses many contradictions, works best on
biology and medicine, and its confidence is not a true probability. It helps you decide what to read next. It does not
replace reading the paper. Details are in the report.
