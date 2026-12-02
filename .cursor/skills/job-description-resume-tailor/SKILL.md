---
name: job-description-resume-tailor
description: Tailor a candidate's canonical resume to a specific job description by reordering, reframing, and tightening evidence-backed content for relevance and ATS readability. Use when the user provides a job description, job posting URL, or role requirements and asks to customize, reorient, or optimize their resume.
---

# Job Description Resume Tailor

## Objective

Create a role-specific resume from the candidate's canonical resume and a supplied job description (JD). Improve relevance by changing emphasis, ordering, wording, and selection of existing evidence. Never manufacture qualifications, responsibilities, tools, employers, dates, metrics, certifications, or outcomes.

## Inputs

Required:
- Canonical resume (prefer the user's current JSON Resume or explicitly supplied master resume).
- Complete job description or a URL whose contents can be retrieved.

Optional:
- Target country/market, seniority, preferred length, output format, and whether to optimize for a particular ATS.
- User corrections or additional evidence that is not yet in the canonical resume.

If the JD URL cannot be accessed, ask the user to paste the JD. Do not infer its contents from the title alone.

## Workflow

1. **Load the source resume**
   - Read the current canonical resume before editing.
   - Preserve its schema, contact details, education, employers, titles, dates, and links unless the user explicitly corrects them.
   - Treat the canonical resume as source data, not as a template that must be copied verbatim.
   - Never overwrite the canonical resume when creating a job-specific version unless the user explicitly asks.

2. **Parse the JD**
   Extract and classify:
   - Target title, level, team/domain, and expected scope.
   - Required vs preferred skills, technologies, and qualifications.
   - Responsibilities and recurring action verbs.
   - Domain terms, architecture concepts, scale/reliability expectations, and business outcomes.
   - Education, certifications, language, location, work authorization, and experience constraints.
   - ATS keywords and exact phrases that are genuinely supported by the candidate's evidence.

3. **Build an evidence map**
   For each JD requirement, map it to one or more concrete resume facts:
   - Direct evidence: explicitly demonstrated in work, projects, education, or certification.
   - Adjacent/transferable evidence: related experience, clearly represented as transferable rather than claimed as direct experience.
   - Unsupported: no evidence in the source material.

   Do not convert adjacent evidence into a direct claim. Do not add unsupported skills merely because the JD contains them.

4. **Choose the positioning**
   - Select a truthful headline and summary aligned to the role's actual focus.
   - Prioritize the most relevant recent experience and accomplishments.
   - Reorder bullets within each role so the strongest JD matches appear first.
   - Rephrase bullets using the JD's terminology only where it accurately describes the underlying work.
   - Emphasize outcomes, scale, ownership, architecture, reliability, performance, and business impact when supported.
   - Keep unrelated experience concise rather than deleting important career history without reason.
   - Select and reorder skills by relevance; do not upgrade proficiency levels without evidence.
   - Keep the candidate's actual seniority. Do not inflate an individual-contributor role into a lead/manager role.

5. **Rewrite with evidence**
   - Use concise, specific, achievement-oriented bullets.
   - Prefer: action + system/problem + technical approach + measurable result/impact.
   - Preserve the exact meaning of metrics. Distinguish baseline, improvement, peak capacity, and current throughput.
   - Keep approximate values approximate (e.g. "approximately 5 payment rails").
   - Never invent a metric to make a bullet stronger.
   - Avoid keyword stuffing, repeated phrases, generic claims ("results-driven", "passionate"), and unsupported superlatives.
   - Use standard ATS-readable section names and plain text structure.
   - Do not put critical information only in tables, columns, graphics, headers, or footers.

6. **Validate**
   Check:
   - Every statement is traceable to the source resume or user-provided correction.
   - Dates, titles, employer names, locations, education, and certification status remain consistent.
   - Required JD terms are included only when supported.
   - No skills, tools, cloud services, frameworks, leadership scope, or domain exposure were silently inferred.
   - Spelling, grammar, tense, punctuation, and consistent bullet style.
   - ATS readability and sensible length (usually 1–2 pages, depending on seniority and market).

7. **Deliver**
   Provide:
   - Tailored resume in the requested format.
   - Short summary of the positioning changes.
   - JD coverage table/list with requirement, evidence, and status (direct / transferable / gap).
   - A concise list of gaps that cannot honestly be represented as experience.
   - Any questions that could materially improve accuracy, but do not block delivery for optional details.

## JSON Resume handling

When the canonical resume is JSON Resume:
- Preserve valid JSON Resume schema and existing section structure.
- Keep the canonical resume unchanged by default.
- If the platform supports resume variants, create a named variant for the company and role, then save the tailored JSON to that variant.
- If variants are unavailable, output a separate JSON file/object named for the target role; do not replace the master resume.
- Validate the final JSON against the JSON Resume schema before saving or exporting.
- Preserve source links and profile URLs unless they are broken or the user asks to change them.

## Candidate-specific evidence notes

Use these only when they are present in the current canonical resume or explicitly confirmed by the user. They are examples of evidence, not permission to add claims that are absent from the loaded source:
- Backend engineering: Java, Spring Boot, Python, REST APIs, microservices, distributed systems, event-driven architecture, Kafka.
- Cloud/platform: AWS, Docker, Kubernetes, Terraform, CI/CD.
- Payments: ACH, Cards, SEPA, BACS, ISO file processing, payment orchestration.
- JPMorganChase work: split payments across approximately five rails; platform throughput improvement to 200 TPS; migration of 10+ microservices to AWS; consolidation of three file-processing services using Kafka, S3, Lambda, and EventBridge; distributed job locking and duplicate transient-job prevention.
- Earlier banking work: OTP authentication, multi-channel notifications, financial data pipelines, and GenAI-enabled workflow automation.
- Earlier ML engineering: computer vision, TensorFlow/PyTorch, cloud ML workflows.
- Education: IIT Madras integrated B.Tech/M.Tech in Metallurgical and Materials Engineering.

Re-read the current resume each run. If a candidate-specific item is not present in the current source, do not use it without confirmation.

## Output quality bar

A good tailored resume should make the fit obvious within the top third of page one, use the employer's vocabulary naturally, show concrete evidence for the most important requirements, and remain completely defensible in an interview. The goal is truthful relevance, not maximal keyword overlap.
