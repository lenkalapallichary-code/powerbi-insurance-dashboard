![Overview](1_Overview.png)

# INSURANCE SALES & PERSISTENCY DASHBOARD (Power BI)

Practice project on dummy data (5,000 policies, 2024-Oct 2025)

## BUSINESS QUESTION

Which branches, channels, products and agents are meeting sales
targets and keeping customers (renewal persistency)?

## TOOLS USED

- Power Query: cleaned data (trimmed and uppercased agent IDs,
  removed duplicates, set data types, merged renewal status)
- Data model: star schema, 6 relationships, date table
- DAX: Total Premium, Policies, Persistency %, Target,
  Achievement %, Premium LY, Premium YTD, Agent Rank
- Dashboard: 3 pages (Overview, Persistency, Agents)

## KEY FINDINGS

1. 2025 target achievement was 108.9%, but 3 branches were
   below target: Visakhapatnam (81%), Andheri (95%) and
   Indiranagar (95.5%).
2. Direct channel persistency was 70.9% against 85.0% for
   Bancassurance. Wealth Builder was the weakest product (72.1%).
3. The top agent by premium (Agent 034) had only 71.7%
   persistency, against the 78.2% average.

## RECOMMENDATIONS

- Start renewal reminders early for Direct and Wealth Builder
  customers.
- Support the three below-target branches.
- Track agents on persistency as well as sales.

## FILES
- Insurance_Sales_Persistency_Dashboard.pbix
- Insurance_Project1_Data.zip
- Screenshots: 1_Overview.png, 2_Persistency.png, 3_Agents.png
