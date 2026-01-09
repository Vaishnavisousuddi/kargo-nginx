# Kargo NGINX PoC

This repository contains Kargo configuration for promoting nginx images
from Amazon ECR into DEV and PROD environments using GitOps.

## Files
- project.yaml      : Kargo project
- warehouse.yaml    : ECR image watcher
- stage-dev.yaml    : DEV promotion
- stage-prod.yaml   : PROD promotion
