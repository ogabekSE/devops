# Product Service — CI/CD Final Project

**Project name:** Product Catalog Service (CI/CD Capstone)
**Author:** Bek
**Stack:** Node.js, Express, Sequelize, Jest, ESLint
**CI/CD:** GitHub Actions (lint + unit tests), Tekton Pipelines on OpenShift (clone → lint → test → build → deploy)

## Description
RESTful service for managing products (create, read, update, delete, list by
name / category / availability) with an automated CI/CD pipeline.

## Run locally
```bash
npm ci
npm run lint
npm test
npm start
```

## Pipelines
- `.github/workflows/workflow.yml` — runs on every push / pull request
- `.tekton/tasks.yml` — Tekton tasks (`cleanup`, `eslint`, `jest-test`)
- `.tekton/pipeline.yml` — OpenShift `cd-pipeline`
- `.tekton/pvc.yml` — PersistentVolumeClaim `oc-lab-pvc`
