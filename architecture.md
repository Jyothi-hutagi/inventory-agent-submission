## System Architecture

User → React UI → Backend API → AI Agent → BigQuery

## Flow
1. User asks a query
2. Backend sends request to AI agent
3. Agent interprets intent
4. Data is fetched from BigQuery
5. Logic is applied:
   - Low stock detection
   - Total stock calculation
6. Response returned to UI

## Key Logic

Total Stock = Current Stock + Open Purchase Orders

Reorder Condition:
If Current Stock < Reorder Level → Alert