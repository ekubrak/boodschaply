# Boodschaply

**Boodschaply** is a modern grocery price comparison web app that helps users find the cheapest items near them. It’s location-aware, privacy-friendly, and designed for fast, simple shopping decisions.

---

Users can:

- Enter grocery items into a list
- Save postcodes of interest (home, work, etc.)
- Find the cheapest stores nearby for each item
- Get transparent pricing information with “last updated” timestamps


---


1. **Price comparison**  
   - Search for an item and see cheapest stores by postcode  
2. **Multi-postcode support**  
   - Users can add multiple postcodes (anonymous cookie-based storage)  
3. **Privacy-friendly**  
   - No login required, no personal addresses collected  
4. **Multilanguage support**  
   - English + Dutch UI for demo purposes  


##  Tech Stack

- **Backend:** Python, FastAPI  
- **Database:** PostgreSQL  
- **Frontend:** React (or Next.js) with i18n (`react-i18next`)  
- **Scraping / Data ingestion:** Custom scripts, respectful to store websites / APIs  
- **Deployment:** Docker + any cloud provider (AWS, GCP, or Railway for MVP)  

---

## Architecture Overview

1. **Backend API**  
   - Handles search, user postcodes, store & product data  
   - Returns JSON with cheapest options per item  

2. **Frontend**  
   - Minimal web UI for searching items, displaying results, and managing postcodes  

3. **Data Layer**  
   - Stores, products, prices, user postcodes tables  
   - Background jobs to update prices periodically  

4. **i18n / Localization**  
   - Translation files for Dutch (`nl.json`) and English (`en.json`)  
   - Currency and number formatting according to locale  

---

## Features

- Find cheapest grocery prices by postcode  
- Save multiple postcodes anonymously  
- Multi-language UI (EN / NL)  
- Transparent “last updated” for price freshness  
- Lightweight, privacy-first design

---

## Safety / Privacy Notes

- No user login required for usage  
- Cookies store anonymous `user_id` to persist postcodes  
- Postcodes are handled minimally; no exact addresses  
- Secrets / API keys are stored in `.env` and never committed  
