# Stacks — Personal PDF Archive

A calm, single-file personal PDF library and reader built with vanilla HTML, CSS, JavaScript, and PDF.js.

## Live App

https://vksgaur.github.io/stacks-app/

## Features

- Drag-and-drop PDF upload with automatic cover thumbnails, page counts, and full-text search indexing
- Built-in PDF.js reader with Paper, Sepia, and Night modes, fit-width/zoom controls, and keyboard navigation (`←` / `→`, `/`, `Esc`)
- Collections, authors, tags, reading statuses, favorites, progress tracking, general notes, and page-pinned bookmarks
- Local-first storage via IndexedDB (`stacks_archive_db`)
- Optional sync with a private GitHub repository (`vksgaur/my-pdf-vault`)

## Connecting Your Private PDF Vault

1. Click the storage status pill in the bottom-left sidebar to open **Storage & GitHub Sync**.
2. Select **GitHub Private Repo**.
3. Enter:
   - **GitHub Username / Owner**: `vksgaur`
   - **Private Repository Name**: `my-pdf-vault`
   - **Branch**: `main`
   - **Fine-Grained PAT**: a token scoped only to `my-pdf-vault` with **Contents: Read & Write** permission.
4. Click **Test Connection & Load**. Your token is stored only in your browser's `localStorage`.
