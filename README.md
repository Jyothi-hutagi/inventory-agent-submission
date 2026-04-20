# Inventory Intelligence Agent

An AI-powered inventory assistant designed for manufacturing use cases.  
Built as part of the Google Cloud Gen AI Hackathon.

---

## 🔹 Vertical
Manufacturing / Inventory Management

---

## 🔹 Problem
Traditional inventory systems rely on dashboards and manual checks, making it difficult to:
- Identify low stock quickly  
- Understand total availability (including open purchase orders)  
- Make timely decisions  

---

## 🔹 Solution
A conversational AI agent that allows users to interact with inventory data using natural language and receive real-time insights.

---

## 🔹 Key Features
- Inventory overview with stock levels & valuation  
- Identification of materials below reorder levels  
- Combines current stock + open purchase orders for accurate availability  
- Warehouse-level inventory insights  
- Conversational interface for querying data  

---

## 🔹 Core Logic

**Total Available Stock = Current Stock + Open Purchase Orders**

**Reorder Condition:**
If current stock is below the reorder level → flagged as critical

---

## 🔹 How It Works
1. User asks a query (e.g., "Which materials are below reorder level?")
2. AI agent interprets intent
3. Relevant data is fetched from BigQuery
4. Business logic is applied:
   - Stock evaluation  
   - Reorder checks  
   - Total stock calculation  
5. Response is generated in natural language

---

## 🔹 Approach
- Built using Google ADK (Agent Development Kit)  
- Uses Gemini 2.0 Flash for reasoning  
- Integrates with BigQuery for real-time inventory data  
- Uses MCP (Model Context Protocol) for tool interaction  

---

## 🔹 Assumptions
- Inventory data is structured and available in BigQuery  
- Reorder levels are predefined  
- Open purchase orders are included in calculations  

---

## 🔹 Tech Stack
- Google ADK  
- Gemini 2.0 Flash  
- BigQuery  
- FastAPI  
- React  
- Cloud Run  

---

## 🔹 Why This Matters
This system simplifies inventory management by:
- Reducing manual effort  
- Enabling faster decision-making  
- Making data accessible through simple queries instead of complex dashboards  

---

## 🔹 Note
Due to submission constraints, this repository focuses on core logic and architecture rather than full deployment setup.