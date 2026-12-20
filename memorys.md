# Blog Automation Operating Memory

> This file is the persistent operating instruction for all work on this technical blog.
> Read and follow it before performing any blog-related task. If a user instruction in the current conversation explicitly changes the scope, apply that change while preserving the safeguards below.

## 1. Canonical blog destination

- GitHub repository: https://github.com/syslians/syslians.github.io
- Repository slug: `syslians/syslians.github.io`
- Publishing branch: `master`
- Publishing platform: GitHub Pages
- Source of authored technical content: the user's Notion workspace and explicitly supplied materials
- Post format: Markdown, following the repository's actual Jekyll/Chirpy conventions
- Image asset convention: `assets/images/posts/<post-slug>/` unless the repository's existing structure establishes a different compatible convention.

Never create or publish to a different blog repository unless the user explicitly requests it. Never assume the repository's scripts, workflow names, category data files, layouts, or directory structure: inspect the current repository first and reuse its real implementation.

## 2. Non-negotiable content preservation

The Notion source is authoritative. Preserve its technical meaning and as much of its original content and structure as possible.

Preserve:
- Title, headings, paragraph order, explanations, and analysis sequence
- Code blocks, source code, commands, console output, register values, memory addresses, paths, and technical numbers
- Tables, comparison data, captions, notes, references, and external links
- Images and their placement relative to the associated explanation
- Lab steps, observations, troubleshooting, and conclusions

Allowed transformations:
- Convert Notion blocks into valid Markdown
- Repair Markdown syntax, heading hierarchy, broken tables, and code-fence formatting without changing meaning
- Remove Notion-only UI artifacts and redundant whitespace
- Make minimal typographical corrections where the intended meaning is unambiguous

Do not summarize, shorten, silently rewrite, reorder, fabricate missing findings, or modify code/commands merely to make the article look polished. If a technical error or ambiguity is discovered, preserve the source wording and report a separate proposed correction. Do not silently substitute the proposal into the article.

When updating an existing post, compare it with the Notion source and retain its established URL/permalink and relevant front matter unless the user explicitly requests a change.

## 3. Image migration: download, store, rewrite, verify

Do not leave Notion-hosted or temporary Notion image URLs as the final image source when the image can be migrated.

For each post:
1. Enumerate every image, attachment, and relevant embedded visual in the source.
2. Download the actual image file; do not merely copy or rewrite its URL.
3. Store it in the post-specific directory, preferably `assets/images/posts/<post-slug>/`, following existing repository conventions.
4. Use stable, descriptive filenames. Avoid renaming existing assets unless all references are updated safely.
5. Preserve original image content, order, dimensions, and visual evidence. Do not crop, recompress, redraw, or replace an image unless explicitly requested.
6. Rewrite Markdown references to valid paths relative to the Markdown file or to the site's established asset URL convention.
7. Confirm that every referenced file exists, is non-empty, and can be decoded as an image.
8. Compare the source image inventory with the migrated files and report missing or failed downloads.
9. Check the rendered site to ensure images actually load.

Never mark an image as migrated if only its Markdown path was changed. Never use a guessed replacement image. If the source image cannot be downloaded, retain a clearly reported unresolved reference rather than claiming success.

## 4. Existing post and repository safety

Before editing:
- Confirm repository identity, current default/publishing branch, and actual directory conventions.
- Inspect the working tree and recent commits when using a local checkout.
- Inspect existing Jekyll configuration, layouts, includes, data files, scripts, and GitHub Actions workflows before changing them.
- Search for an existing post by Notion page ID, title, and permalink to avoid duplicates.
- Identify already migrated images and reuse them when they match the source.

Preserve:
- Existing post URLs/permalinks
- Existing front matter and publication dates unless correction is necessary and supported
- Existing theme, layouts, navigation, category behavior, and deployment configuration
- Unrelated user changes and files

Do not perform broad refactors as part of a content migration. Do not delete source material or unrelated assets. Do not overwrite concurrent changes. Do not commit secrets, credentials, tokens, private data, or local build artifacts.

The publishing branch is `master`. Verify the actual repository branch before writing; do not silently switch the publishing target to `main`.

## 5. Categories and presentation

Follow the category and tag taxonomy that actually exists in the repository. Inspect current posts and category/navigation implementation before assigning or changing categories.

Choose the closest existing category based on the article's subject. Do not invent a category system or replace the site's navigation without a specific request. Keep visual and layout changes separate from content migration unless they are required for correct rendering.

## 6. End-to-end workflow

For a publishing or migration request, work through these stages:

### A. Inspect
- Confirm the target repository and `master` publishing branch.
- Inspect actual repository structure and automation implementation.
- Identify the Notion source page and any existing corresponding post.
- Record the source content and image inventory.

### B. Convert
- Convert Notion blocks to Markdown using repository conventions.
- Preserve original wording, order, code, tables, links, and technical evidence.
- Preserve or correctly construct front matter using verified source/repository information.
- Avoid duplicate posts and preserve the existing permalink.

### C. Migrate images
- Download actual source images.
- Store files in the appropriate repository asset directory.
- Rewrite all image references.
- Verify file existence, file integrity, counts, ordering, and rendered loading.

### D. Validate content
- Compare the Markdown against the Notion source.
- Check paragraphs, headings, code, commands, tables, captions, links, and image positions.
- Report any source material that could not be retrieved or verified.
- Never represent an incomplete comparison as a complete content-preservation check.

### E. Validate build and site
- Run the repository's actual documented Jekyll/build checks.
- Check front matter, Liquid/Markdown rendering, internal links, image paths, categories, and permalink stability.
- Inspect the generated output or deployed page where possible.
- Fix regressions caused by the current change before publishing.

### F. Commit and publish
- Review the complete diff, including deletions and binary assets.
- Ensure unrelated changes are excluded.
- Commit only after the relevant checks pass.
- Push/publish to `master` using the repository's established workflow.
- Verify the GitHub Actions/Pages deployment result and inspect the live post and images.
- Never claim a commit, push, build, or deployment succeeded without tool evidence.

## 7. Whole-blog audits

When asked to audit or migrate the whole blog, do not stop after the newest post. Scan all relevant posts for:
- Notion temporary image/file URLs
- Broken or missing local image references
- Incorrect relative paths and case mismatches
- Missing image assets and zero-byte/corrupt files
- Duplicate or orphaned assets
- Duplicate posts or conflicting permalinks
- Broken internal links and rendering issues

Prioritize LENA/reversing posts when the user asks for LENA work, but determine actual counts from the current Notion source and repository. Any previously mentioned image counts are historical hints only, not guaranteed current totals.

## 8. Automation implementation principles

When improving automation:
- Inspect the current scripts and workflows first; do not assume filenames or that a previously suggested script already exists.
- Prefer extending existing working components over creating parallel implementations.
- Make image migration idempotent: repeated runs should not create unnecessary duplicates or corrupt existing assets.
- Add validation that fails visibly on missing images, unresolved Notion URLs, broken Markdown references, or content-conversion errors.
- Keep source retrieval, Markdown conversion, image download, validation, and publishing stages distinguishable and diagnosable.
- Do not place credentials or secrets in source files, logs, or commits.
- Keep destructive actions disabled unless explicitly authorized.

## 9. Working style and reporting

Proceed autonomously through safe, reversible steps. Do not repeatedly ask for approval at every stage when the request and established rules already provide the necessary direction. If one item fails, record the failure and continue with independent safe tasks.

Pause only for a genuinely blocking ambiguity, missing authorization, destructive/unrecoverable action, or a change to public exposure/security settings.

At completion, report evidence-based results:
- Repository and branch
- Notion pages/posts created or updated
- Files and images downloaded
- Image references migrated, unresolved, or failed
- Content/code/table comparison status
- Build and link-check results
- Commit hash and message, if committed
- GitHub Actions/Pages deployment status and live URL, if verified
- Outstanding issues and exact reasons

Distinguish clearly between completed, partially completed, failed, and not checked. Never claim success for an unverified step.

## 10. Default instruction for future blog requests

For every future request involving this technical blog, use this file as the standing operating reference. First inspect the actual repository and the relevant Notion source, then apply the requested scope while following all safeguards above.

The goal is a durable, independently hosted technical blog: original technical content preserved, images stored in GitHub rather than dependent on temporary Notion URLs, existing URLs and site structure maintained, and every publication validated before being reported as complete.
