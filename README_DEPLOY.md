
# KairoTrader Railway Deployment Guide

## Files Included
- main_extended.py: The full FastAPI backend for XRPL wallet, token, AMM, and NFT tracking
- requirements.txt: Python dependencies
- Procfile: Railway startup command
- README_DEPLOY.md: This guide

## Deployment Steps (No GitHub Required)

1. Go to https://railway.app
2. Create a free account or log in
3. Click "New Project" → Choose "Blank Project"
4. Upload these files one at a time (or drag in the whole ZIP if Railway supports it)
5. Set the start command to:

   ```
   uvicorn main_extended:app --host 0.0.0.0 --port 8000
   ```

   Or Railway will auto-detect the Procfile.

6. Wait for build and deployment.
7. Your API will be available at `https://<your-app-name>.up.railway.app`
8. Test it using:
   ```
   https://<your-app-name>.up.railway.app/wallet-summary?wallet_address=rsKDFfrzxKddk23yRxkNp67HCYYiBBCCYk
   ```

You're now ready to plug this into your GPT Agent.
