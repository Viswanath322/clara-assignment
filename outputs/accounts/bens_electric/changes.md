# Clara Answers Automation Pipeline

## Overview

This project builds a zero-cost automation pipeline that converts demo and onboarding calls into structured Retell agent configurations.

Pipeline A:
Demo call → account memo → agent spec (v1)

Pipeline B:
Onboarding call → update memo → agent spec (v2) → changelog

## Architecture

Input:
Dataset transcripts

Processing:
n8n automation workflows

Outputs:
Structured JSON artifacts stored locally

## Folder Structure

dataset/
demo_calls/
onboarding_calls/

outputs/
accounts/<account_id>/v1
accounts/<account_id>/v2

workflows/
n8n workflow exports

## Setup

1. Install Docker
2. Run n8n container
3. Import workflows
4. Place dataset transcripts
5. Run pipeline

## Outputs

For each account:

v1/
account_memo.json
agent_spec.json

v2/
account_memo.json
agent_spec.json

changes.md

## Limitations

Uses transcripts instead of audio transcription to maintain zero cost.

## Improvements

- Add automated speech-to-text
- Add dashboard for account monitoring
- Add automated diff viewer