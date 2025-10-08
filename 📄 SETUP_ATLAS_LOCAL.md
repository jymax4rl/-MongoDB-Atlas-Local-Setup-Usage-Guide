# 🧩 MongoDB Atlas Local — Setup & Usage Guide

This document explains how to install, configure, and connect to a **MongoDB Atlas Local deployment** on Windows using **Docker** and the **Atlas CLI**.  
It also includes notes on using MongoDB as a backend for a **Soninké ChatGPT / RAG application**.

---

## 🚀 1. Installation Summary

### Requirements
- **Docker Desktop** (running, WSL2 backend enabled)
- **MongoDB Atlas CLI** ≥ v1.43.0  
- **mongosh** ≥ v2.5.0  
- Optional: Python / Node.js for development

### Steps

```powershell
# 1️⃣ Install Atlas CLI (Windows)
winget install --id MongoDB.MongoDBAtlasCLI

# 2️⃣ Verify installation
atlas --version

# 3️⃣ Authenticate with MongoDB
atlas auth login

# 4️⃣ Setup local deployment (creates docker container)
atlas deployments setup

# 5️⃣ List local deployments
atlas deployments list

# 6️⃣ Connect to MongoDB via mongosh
atlas deployments connect atlas-local
# → choose "mongosh" when prompted
