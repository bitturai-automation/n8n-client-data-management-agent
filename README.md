# 🚀 Client Data Management Automation Agent (n8n)

## 📌 Overview

This project is a client data management automation workflow built using n8n.

The workflow fetches customer records, processes structured data, performs conditional routing based on country, and transforms fields for clean output handling.

This demonstrates real-world data automation, structured field mapping, and decision-based workflow logic.

---

## 🏗 Workflow Architecture

Manual Trigger  
→ Customer Datastore  
→ Google Sheets Data Fetch  
→ Field Transformation (Set Node)  
→ IF Condition (Country Check)  
→ Structured Output Handling  

---

## 🔄 How It Works

1. Workflow is manually triggered.
2. Customer data is fetched from n8n datastore.
3. Additional client data is retrieved from Google Sheets.
4. Fields are cleaned and transformed:
   - Full Name created by combining first and last name
   - Email mapped
   - Phone number structured
   - Country mapped
   - Customer ID formatted
5. IF node checks if customer country equals "China".
6. Based on condition:
   - Specific structured output is generated.
   - Alternate routing handles remaining records.

---

## 🛠 Tech Stack

- n8n (Workflow Automation)
- Google Sheets Integration
- n8n Datastore
- Conditional IF Node Logic
- Field Mapping & Data Transformation
- Structured JSON Output Handling

---

## 📊 Key Features

- Automated client data retrieval
- Field merging & transformation logic
- Conditional routing architecture
- Structured data standardization
- Clean workflow design pattern
- Decision-driven automation logic

---

## 🎯 Practical Use Cases

- CRM preprocessing system
- Data cleaning automation
- Regional data routing
- Client segmentation logic
- Backend automation pipelines
- Data normalization workflows

---

## 🚀 Business Value

- Eliminates manual spreadsheet handling
- Automates structured data formatting
- Enables rule-based client segmentation
- Improves operational efficiency
- Scalable automation architecture

---

## 🔮 Future Enhancements

- Add automatic database storage
- Add Slack notification for filtered regions
- Integrate Airtable or PostgreSQL
- Add logging & monitoring
- Convert to scheduled automation

---

## 📂 Repository Contents

- Client data management agent.json → n8n workflow export
- README.md → Documentation

---

## 👨‍💻 Author

Bittu Rai  
AI Automation Engineer  
GitHub: https://github.com/bitturai-automation  
LinkedIn: https://linkedin.com/in/bitturai  

---

⭐ Star this repository if you found it useful.


<img width="852" height="337" alt="image" src="https://github.com/user-attachments/assets/22c48251-f305-4d62-b1fe-0c2a6d9dda54" />
