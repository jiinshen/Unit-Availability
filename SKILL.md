---
name: propkini-project-info
description: Compile Malaysian property project information from Propkini and local project files. Use when the user asks for project info, project details, a project summary, or similar requests such as "[project name] info", "give me [project name] info", "compile [project name]", or "[project name] project information". Follow the user's fixed project-info format, prioritize local project-folder PDFs only when needed, ask before rendering or extracting PDFs, and mark unavailable fields clearly when source information is missing.
---

# Propkini Project Info

Use this workflow whenever the user asks for property project information, even if they do not say "project info" exactly.

## Source Rules

1. Search the current workspace for a matching project folder.
2. If local PDFs are available in the project folder, list the relevant PDF file names and ask the user to confirm they are correct before rendering or extracting them.
3. Use local PDFs only when needed to fill missing or detailed fields.
4. If no PDF file is available, proceed with available Propkini/project-page information.
5. Do not use outside sources unless the user explicitly asks for them.
6. If a field cannot be found in the available source, write `Unavailable in provided source / Propkini info`.
7. Avoid guessing. Calculated values are allowed only when the source data is present; label them as calculated.

## Required Output Format

Always use this order and these headings/fields:

```text
Developer
F-hold / L-hold
Completion Date
Title
Location
Density
Units per floor
Towers
Storeys
Land size
Price Range
Built-up size
Layouts
Furnishings

Layout Type & Sizes

Price psf
Increment per floor
Maintenance Fee
Downpayment
Booking Fee

Furnishing & Fittings Given

Sales Package & Rebates

Project Facing

Car Park Level
Speed Ramp
Sky Facilities
Ceiling Height
Lift Unit
Break Tank
Visitor Carpark
```

## Formatting Guidance

- Use a clear table for the main field list when it improves readability.
- Use a separate table for `Layout Type & Sizes`.
- Keep sales package, furnishing, facing, and car park notes separate and easy to copy.
- For unavailable fields, state the unavailable note directly in the field.
- Include source caveats briefly, especially when only Propkini page info was available and no PDFs were provided.

## PDF Confirmation Prompt

When PDFs exist and are needed, ask a concise confirmation before extracting or rendering:

```text
I found these PDF files for [project name]:
- [file 1]
- [file 2]

Which file(s) should I use for the missing details? I’ll only extract/render the ones you confirm.
```

If the user confirms, proceed with the confirmed PDFs only.
