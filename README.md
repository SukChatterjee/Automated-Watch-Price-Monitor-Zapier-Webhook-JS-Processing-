# ⌚ Automated Watch Deal Tracker  
### Zapier + SerpAPI + JavaScript

---

## 🚀 Overview

Automated e-commerce price monitoring system that tracks the best deals for a specific watch model using **SerpAPI (Google Shopping engine)** and delivers curated daily email alerts.

The workflow runs automatically every day, retrieves live pricing data, processes it using JavaScript logic, and sends structured deal summaries via Gmail.

Built as a lightweight, serverless automation pipeline using Zapier.

---

## 🎯 Problem Statement

Tracking watch prices manually across multiple sellers is inefficient and time-consuming.

This automation system:
- Fetches live pricing data daily  
- Identifies the lowest-priced and best-value listings  
- Filters irrelevant or duplicate results  
- Sends structured deal alerts automatically  
- Eliminates manual monitoring effort  

---

## 🏗️ Architecture

### 1️⃣ Daily Trigger  
**Schedule by Zapier**  
Runs automatically every day.

### 2️⃣ Data Retrieval  
**Webhooks by Zapier (GET)**  
Calls SerpAPI to fetch Google Shopping results for a specific watch model.

API query parameters:
- Engine: `google_shopping`
- Query: Watch model name
- Location: Optional (e.g., US)
- Output: Structured JSON pricing data

---

### 3️⃣ Data Processing  
**Code by Zapier (JavaScript)**  

Processes the API response:
- Extracts product title, price, seller, and link  
- Filters entries without valid prices  
- Sorts results by lowest price  
- Selects top-value deals  
- Formats structured email output  

---

### 4️⃣ Email Delivery  
**Gmail Integration**

Sends a formatted daily summary email including:
- Best deal of the day  
- Top alternative deals  
- Seller information  
- Direct product links  

---


## 🔄 Workflow Flow

<img width="673" height="712" alt="image" src="https://github.com/user-attachments/assets/1b7e2008-1d4b-461a-8a79-a927a725e084" />


---

## 🛠 Technologies Used

- Zapier
- SerpAPI (Google Shopping API)
- Webhooks (REST API)
- JavaScript (ES6)
- Gmail Integration
- JSON Parsing & Data Transformation

---

## 🧠 JavaScript Logic

```javascript
const results = JSON.parse(inputData.raw).shopping_results;

const filteredDeals = results
  .filter(item => item.price)
  .sort((a, b) => 
    parseFloat(a.price.replace('$','')) - 
    parseFloat(b.price.replace('$',''))
  )
  .slice(0, 5);

const emailContent = filteredDeals.map(deal => {
  return `• ${deal.title}
Price: ${deal.price}
Seller: ${deal.source}
Link: ${deal.link}\n`;
}).join("\n");

return { formattedReport: emailContent }
```

## 💼 Business Applications

This architecture can scale to:

E-commerce price intelligence systems

Competitor price monitoring

Affiliate marketing automation

Retail discount tracking

Product availability alerts

Deal aggregation platforms

## 📈 Business Impact

Reduces manual deal tracking effort

Enables automated affiliate monetization

Demonstrates real-world API integration

Showcases workflow automation design

Easily extensible to multi-product monitoring

## 🔮 Future Enhancements

Add price threshold alerts

Store historical pricing in Google Sheets

Add Slack / Telegram notifications

Integrate AI-based deal summarization

Build a front-end dashboard (Streamlit / Next.js)

Multi-watch portfolio monitoring

👩‍💻 Author

Sukanya Chatterjee


---






