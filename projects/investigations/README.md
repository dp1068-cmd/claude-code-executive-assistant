# Investigations Folder — Project Template & Initialization Guide

**Purpose:** This folder contains the template and methodology for initializing new projects in the `/projects/` directory.

---

## WHAT IS THIS FOLDER?

This is a **meta-project folder** that serves as:
1. A **template** for new project creation
2. A **reference** for the investigation/exploration methodology
3. An **example** of how project CLAUDE.md files should be structured

---

## HOW TO CREATE A NEW PROJECT

When you're ready to start a new project:

### Step 1: Create the Project Folder
```
projects/[new-project-name]/
├── CLAUDE.md          (Copy the template from investigations/)
├── TODO.md            (Create project-specific task tracking)
└── INSIGHTS.md        (Create findings/discoveries file)
```

### Step 2: Use This Template

Copy the structure from `investigations/CLAUDE.md`:

```markdown
# Tasks

You are a business analyst that specialises in a [industry, project]
that I hired to audit the [data type] in this folder.
I am a [role] and my intent is to [intent].

Explore every file. Find patterns, anomalies, and surprises.
Create a findings report ranked by impact.

# Rules

1. Before anything else, check the todos file.
2. If it doesn't exist, create it first.
3. List every file that needs processing.
4. As you finish each file, check it off.
5. Create an insights file. Add findings after each file.
6. Always update both files before moving on.
7. If memory resets, read this file first. Check todos and keep going.
```

### Step 3: Fill in the Bracketed Variables

Replace these with YOUR project specifics:
- **[industry, project]** — Your domain (e.g., "Children's Publishing for Personalized Storybooks")
- **[data type]** — What you're auditing (e.g., "customer feedback, order data, website analytics")
- **[role]** — Your role (e.g., "Founder", "Product Manager", "Business Owner")
- **[intent]** — Your goal (e.g., "understand customer satisfaction", "identify growth opportunities", "optimize operations")

### Step 4: Create Project TODOs and INSIGHTS Files

**TODO.md** — Track files to process:
- List all files that need analysis
- Check them off as completed
- Update continuously

**INSIGHTS.md** — Dump findings as you go:
- What patterns emerged?
- What surprised you?
- What do these findings mean?
- What should you do about them?

---

## EXAMPLE: New Project Initialization

Let's say you're creating a "Customer Feedback Analysis" project:

```
projects/customer-feedback-analysis/
├── CLAUDE.md
│   └── Task: "You are a business analyst specializing in
│        Customer Experience who I hired to audit feedback data.
│        I'm a Founder and my intent is to understand customer
│        pain points and improve product satisfaction."
├── TODO.md
│   └── Lists all feedback sources (emails, surveys, support tickets, etc.)
└── INSIGHTS.md
    └── Findings as you discover them
```

---

## KEY PRINCIPLES

### Generalized (Always the Same)
- Use this task/rules structure
- Track with todos and insights files
- Explore before asking specific questions
- Document findings continuously
- Archive, never delete

### Differentiated (Changes Per Project)
- The [bracketed] task details are unique to YOUR project
- Your domain expertise shapes how you interpret findings
- TODO items are specific to what YOU need to analyze
- INSIGHTS reflect YOUR project's context and goals
- Rules stay the same, but application varies by domain

---

## WHEN TO CREATE A NEW PROJECT

Create a new project folder when:
- You have a new body of data/files to explore and analyze
- You need a dedicated workspace with project-specific guidelines
- You want to isolate work from other active projects
- You're starting a completely new initiative or audit

---

## AFTER THE INITIAL EXPLORATION

Once you've completed the initial exploration (explored all files, created findings report):
1. Review the INSIGHTS file
2. Identify which findings surprise you most
3. Ask targeted, specific questions about those surprises
4. Document deeper analysis as you go
5. Update the INSIGHTS file with more detailed recommendations

---

## REMEMBER

The **methodology is generalized** (works for any project), but your **execution is differentiated** (specific to that project's needs, domain, and context).

When you start a new project, bring the framework but leave the generic thinking behind.
