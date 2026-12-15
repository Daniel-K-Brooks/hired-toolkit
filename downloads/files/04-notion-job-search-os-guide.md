# 3-Minute Setup Guide: Notion Job Search Pipeline OS

Use `04-notion-job-search-pipeline.csv` to create an interactive job-search command center in Notion (or open it directly in Google Sheets / Excel).

---

## Step 1: Import Into Notion (60 Seconds)
1. Open Notion and create a new blank page titled **Job Search OS**.
2. Click the `•••` menu in the top-right corner → select **Import** → choose **CSV**.
3. Select `04-notion-job-search-pipeline.csv`. Notion immediately converts it into a structured **Database Table** with 3 realistic sample rows.

## Step 2: Convert Key Columns to Smart Property Types (90 Seconds)
Click each column header → **Edit property** → **Type**:
- `Tier` → **Select** (`Tier 1`, `Tier 2`, `Archive`)
- `Fit Score` → **Number**
- `Stage` → **Select** (Color-code in order: `Saved`, `Applied`, `Outreach Sent`, `Recruiter Screen`, `Hiring Manager / Panel`, `Final Round`, `Offer`, `Closed / Archived`)
- `Date Applied` → **Date**
- `Next Follow-Up Date` → **Date**
- `Outreach Sent` → **Select** (`Yes (LinkedIn DM)`, `Yes (Email)`, `Warm Referral`, `No`)

## Step 3: Add Two High-Leverage Views (30 Seconds)
Click `+` next to the default Table view tab to create:
1. **Board View ("Active Pipeline"):** Group by `Stage` so you can drag cards cleanly from `Applied` → `Outreach Sent` → `Recruiter Screen` → `Offer`.
2. **Table View ("Follow-Ups Due"):** Filter where `Next Follow-Up Date` is **On or before Today** AND `Stage` is **not** `Closed / Archived`. Check this view for 5 minutes every morning so zero warm leads slip through the cracks.

## Step 4: Use Each Row as Your Role Workspace
Click **Open** on any company row to expand its Notion page body and paste inside:
- The raw Job Description (in case the employer takes the posting down before your interview!)
- Your Chapter 3 JD Decoder Role Brief
- Your Chapter 6 Interview Intelligence Brief & post-call notes

*(Delete the 3 sample rows once you add your first real Tier 1 application.)*
