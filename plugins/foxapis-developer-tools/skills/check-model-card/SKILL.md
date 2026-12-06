---
name: check-model-card
description: Read a Hugging Face model's licence, task, downloads and last update before the user builds on it. Use when the user names a model id.
---

# Check a model before building on it

Steps
1. Get the exact model id (for example org/name).
2. Call huggingface_model (server foxapis, key needed) with model_id.
3. Report the licence, task, library, downloads, likes and last update. Say that this does not run the model or search for models by keyword.
