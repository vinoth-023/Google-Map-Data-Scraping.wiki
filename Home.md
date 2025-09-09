
# 📍 Google Map Data Scraping

## 📌 Overview

This project automates the scraping of **business data from Google Maps**.
It extracts **company name, address, contact details, website links, reviews, and ratings** to build structured datasets for business intelligence and lead generation.

---

## ⚙️ Key Features

* **Automated Business Search** → Scrapes based on keywords, district, or pincode.
* **Detailed Data Extraction** → Captures business overview, phone numbers, websites, ratings, and reviews.
* **Structured Output** → Data stored in Firestore and exportable to Excel/CSV.
* **Scalable** → Works across multiple categories and locations.

---

## 🔄 Workflow

1. **Input** → Provide search query (e.g., *“building consultant in Erode 638001”*).
2. **Scraper opens Google Maps** and navigates through search results.
3. **Extracted fields** include:

   * Business/Company Name
   * Address
   * Phone Number
   * Website
   * Ratings & Reviews
   * Category / Work Type
4. **Data stored** in Firestore with options to download as Excel.
5. **Frontend** → Displays results in a clean searchable table.

---

## 📸 Sample Output Screenshots

![WhatsApp Image 2025-09-09 at 22 17 58_0e9346a7](https://github.com/user-attachments/assets/daf5db58-31a6-4918-9da4-0a1b9a414bd9)
![WhatsApp Image 2025-09-09 at 22 17 59_765624dd](https://github.com/user-attachments/assets/da003996-efb8-47da-ba65-c6d161128fca)
![WhatsApp Image 2025-09-09 at 22 17 59_0554e81e](https://github.com/user-attachments/assets/44de2b5c-d9ec-4e51-b6d0-335fc1d765fb)

---

## 🚀 Tech Stack

* **Node.js + Puppeteer** → Automates Google Maps navigation & scraping
* **Pandas** → Data cleaning
* **Bootstrap/Tailwind** → Table-based frontend UI
* **Excel/CSV Export** → Offline data use

---

## ✅ Use Cases

* **Lead Generation** → Build business contact lists.
* **Market Research** → Compare businesses in different regions.
* **Review Analytics** → Analyze customer sentiment for industries.

