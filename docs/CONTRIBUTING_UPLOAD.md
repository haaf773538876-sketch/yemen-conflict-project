# Safe Upload Instructions

The repository is currently private. Upload in small, reviewed stages.

## 1. Infographics (Windows / GitHub website)

1. Download the approved infographic ZIP supplied with the project.
2. Extract it locally.
3. Open `assets/infographics/` in this repository.
4. Choose **Add file → Upload files**.
5. Upload only the six approved PNG files.
6. Commit with a message such as `Add project introduction infographics`.

Do not upload older composite drafts or unrelated generated images.

## 2. Source code and notebooks (Google Colab)

The main project workspace is:

`/content/drive/MyDrive/yemen_conflict_project_new/`

Use a curated staging folder. Copy only reviewed `.py`, `.ipynb`, and documentation files into the matching track folders. Review notebooks before upload and remove output cells that may expose local paths, personal data, access tokens, API keys, or restricted source content.

Do not copy the whole Drive project directory into GitHub.

## 3. Authentication from Colab

Use a fine-grained GitHub Personal Access Token scoped only to this repository, with **Contents: Read and write**. Enter it through a hidden password prompt (for example, Python `getpass`) and never paste it into a notebook cell, script, chat, README, or Git remote URL.

## 4. Do not upload

- `kaggle.json`, `.env`, API keys, passwords, access tokens, or credential files.
- Raw ACLED, UCDP, YDP, or other datasets unless redistribution rights and file-size constraints have been reviewed.
- The extracted UCDP GED CSV (approximately 261 MB in the project history).
- Google Drive personal files or private data.
- Intermediate bundles and temporary artifacts that have not been reviewed.

Prefer source references, metadata, checksums, and reproducible acquisition instructions for large or restricted datasets.

## 5. Preserve project integrity

- Keep Track 1, Track 2, and Track 3 in separate directories.
- Do not modify the registered Phase 10S forecast or its evaluation protocol.
- Do not label planned platform features as completed.
- Keep each upload in a separate, descriptive commit.
