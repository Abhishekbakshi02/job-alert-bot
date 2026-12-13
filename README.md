# Job Alert Bot

This is a small project that checks company career pages for me and sends me an email when it finds a job I can apply to.

I made it because there are very few jobs for freshers in AI and machine learning, and I did not want to miss any of them. It runs by itself every day, so I don't have to open hundreds of career pages by hand. It also costs nothing, because it only uses free tools.

## What it does

1. Reads a list of company career pages from `companies.json`.
2. Gets all the open jobs from each page.
3. Keeps only jobs with titles like AI Engineer, ML Engineer or LLM Engineer. Intern roles and AI trainer roles are dropped here.
4. Reads the full job description with an AI model and checks two things:
   - The job is for freshers or entry level (0 to 2 years of experience).
   - The job is remote for anyone, or it is in India.
5. If both are true, it makes a resume that fits that job. It only uses things that are already true about me. It never adds skills I don't have.
6. Sends me an email with the job link and the resume as a PDF.
7. Saves the job in `seen_jobs.json` so I never get the same job twice.

If the job description has questions for the applicant, it also writes draft answers and puts them in the email.

## Career page platforms it can read

- Greenhouse
- Lever
- Ashby
- Workable
- SmartRecruiters
- Workday
- Pages that have job data inside the page (JSON-LD)

I only have to paste the career page link. The bot finds out the platform by itself.

## How it runs

It runs on GitHub Actions every day at 6 PM IST. I can also start it by hand from the Actions tab. There is a second small workflow that removes repeated companies from `companies.json`.

## Main files

All the code is inside the `job-alert-bot` folder.

- `main.py` - runs everything from start to end
- `platform_detector.py` - finds which platform a career page uses
- `fetchers/` - one file for each platform
- `title_filter.py` - the job title keywords to keep and to skip
- `classifier.py` - asks the AI if a job is a match
- `resume_tailor.py` - changes the resume to fit one job
- `resume_builder.py` and `latex_renderer.py` - make the resume PDF
- `notifier.py` - sends the email
- `llm_client.py` - talks to the AI services and tries the next one if one fails
- `companies.json` - the list of companies to check
- `resume_data.json` - my resume details
- `knowledge_base.md` - notes about my projects. The bot picks the best ones for each job.
- `seen_jobs.json` - jobs that are already checked

## How to set it up

1. Copy this repo to your own GitHub account. Keep it private.
2. Add these secrets in Settings > Secrets and variables > Actions:
   - `GROQ_API_KEY`
   - `GEMINI_API_KEY`
   - `NVIDIA_API_KEY`
   - `BREVO_API_KEY`
   - `SENDER_EMAIL`
   - `NOTIFY_EMAIL`
3. Put your own details in `resume_data.json` and `knowledge_base.md`.
4. Add your companies to `companies.json`. Each one needs a name and a career page link.
5. Run the workflow once by hand to test it.

## Things to know

- It only uses free plans, so the AI services have daily limits. If one stops working, the bot tries the next one.
- A career page that loads its jobs with JavaScript only (no known platform) may not work.
- It only answers questions that are written inside the job description. Questions on the separate apply form are not read.
- Always read the resume and the job before you apply. The bot is a helper, not a replacement for checking.
