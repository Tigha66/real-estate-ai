# Real Estate AI Agent - Service Plan

## What It Does

1. **24/7 Virtual Assistant** - Handles inquiries on WhatsApp/Telegram
2. **Lead Qualification** - Asks budget, timeline, location questions
3. **CRM Logging** - Saves leads to Google Sheets
4. **Listing Alerts** - Scrapes MLS/Zillow for new listings matching client criteria
5. **Personalized Notifications** - Sends alerts via messaging

---

## Features

### Lead Management
- Auto-respond to inquiries 24/7
- Qualify leads with questions:
  - Budget range?
  - Timeline?
  - Location preference?
  - Property type?
- Log to CRM/spreadsheet

### Listing Monitoring
- Daily cron job to check for new listings
- Match against client criteria
- Send personalized alerts
- Track price changes

### Communication
- WhatsApp integration
- Telegram integration
- Email notifications
- SMS follow-ups (optional)

---

## Pricing Tiers

| Tier | Price | Features |
|------|-------|----------|
| Starter | $149/mo | Basic lead handling, 1 channel |
| Pro | $349/mo | Full automation, CRM, alerts |
| Enterprise | $699/mo | Multiple agents, custom integrations |

---

## Setup Requirements

### Skills Needed
- gog (Google Sheets/CRM)
- brave-search (Web search for listings)
- WhatsApp/Telegram channel skills
- cron for scheduled tasks

### Configuration
1. Connect Google Sheets for CRM
2. Set up listing search queries
3. Configure lead qualification questions
4. Add cron jobs for monitoring

---

*Plan created: 2026-03-01*
