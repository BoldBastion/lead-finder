[Lead Finder](https://apify.com/amr-mando/lead-finder?fpr=data)

# ✅ Leads Finder with Email ($1.5/1k) Apollo Alternative

**Say goodbye to Apollo, Zoominfo, Lusha, Crunchbase, Searchleads - similar if not better quality leads for 1/10th the price**

**🔗 Your URL Link will ONLY be used to extract the filters and parameters needed, we use a complex flow explained below to ensure your leads matches your target filters**, please note this is not a scraper, we do not copy any platform leads.

**⏱️ 20-70 minutes per 1k results**

**⚠️ WARNING: Don't start more than 1 run at the same time**

**To check the available leads in your link/filter parameters, you can view it after 60 minutes when it gets shown in the 'log' section of the active run!**

**🎯 Free plan: Maximum 50 results 💡 We don't get paid for free users usage, that's why we had to sadly limit it.**

## Introduction

Lead finder with Email & Phone Number and more

- No more manual copy-paste or export limits
- Transparent, made for users satisfaction without cutting any corners

## Use Cases

- **Sales prospecting**: Build targeted outreach lists with verified emails and LinkedIn URLs
- **Recruitment**: Export candidate lists with enriched company data
- **Market research**: Analyze companies by industry, size, revenue, and Pain Points
- **Lead generation**: Create multi-source lists by running multiple searches and deduping
- **CRM imports**: Get clean CSV files ready for Salesforce, HubSpot, Pipedrive, etc.

## Input

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `url` | string | required | Your lead platform search or list URL |
| `maxResults` | integer | 10000 | Max results (1-10,000; free plan: 50 max) |
| `verifyEmails` | boolean | false | Verify all scraped emails for deliverability (Cost: $0.2/1000 results). Do NOT abort the run while verification is in progress — it runs at the very end and aborting will lose results while still being charged. |
| `cookies` | string | required | Cookies from your lead platform in JSON format (use EditThisCookie v3 extension). Any free B2B platform account works — no premium needed. |
| `country` | string | US | Select the country nearest to where you are currently located |

## Supported Countries

**73 countries supported.** Use country names or ISO codes (e.g. `United States`, `US`, `Germany`, `DE`). `Europe` is also accepted and expands to all 31 supported European countries automatically.

🇺🇸 United States, 🇨🇦 Canada, 🇬🇧 United Kingdom, 🇦🇺 Australia, 🇩🇪 Germany, 🇮🇳 India, 🇫🇷 France, 🇧🇷 Brazil, 🇲🇽 Mexico, 🇯🇵 Japan, 🇨🇳 China, 🇸🇬 Singapore, 🇰🇷 South Korea, 🇿🇦 South Africa, 🇳🇱 Netherlands, 🇮🇪 Ireland, 🇪🇸 Spain, 🇮🇹 Italy, 🇨🇭 Switzerland, 🇸🇪 Sweden, 🇧🇪 Belgium, 🇵🇱 Poland, 🇦🇪 UAE, 🇩🇰 Denmark, 🇳🇴 Norway, 🇫🇮 Finland, 🇦🇹 Austria, 🇳🇿 New Zealand, 🇦🇷 Argentina, 🇨🇴 Colombia, 🇵🇹 Portugal, 🇹🇷 Turkey, 🇸🇦 Saudi Arabia, 🇳🇬 Nigeria, 🇰🇪 Kenya, 🇪🇬 Egypt, 🇨🇱 Chile, 🇨🇿 Czech Republic, 🇬🇷 Greece, 🇷🇴 Romania, 🇭🇺 Hungary, 🇭🇰 Hong Kong, 🇹🇼 Taiwan, 🇷🇺 Russia, 🇮🇩 Indonesia, 🇲🇾 Malaysia, 🇹🇭 Thailand, 🇵🇭 Philippines, 🇻🇳 Vietnam, 🇵🇰 Pakistan, 🇲🇦 Morocco, 🇺🇦 Ukraine, 🇸🇰 Slovakia, 🇭🇷 Croatia, 🇷🇸 Serbia, 🇧🇬 Bulgaria, 🇱🇹 Lithuania, 🇱🇻 Latvia, 🇪🇪 Estonia, 🇸🇮 Slovenia, 🇰🇼 Kuwait, 🇶🇦 Qatar, 🇧🇭 Bahrain, 🇴🇲 Oman, 🇯🇴 Jordan, 🇱🇧 Lebanon, 🇧🇩 Bangladesh, 🇵🇪 Peru, 🇪🇨 Ecuador, 🇺🇾 Uruguay, 🇻🇪 Venezuela, 🇬🇭 Ghana, 🇪🇹 Ethiopia

**Not supported:** other continents as a whole (Asia, Africa, etc.), sub-state/city-level filters, and any country not listed above. If an unsupported location is detected the run will stop with an error.

## Output

Results are exported to CSV and saved in the Dataset with the following fields:

```
{
  "first_name": "John",
  "last_name": "Smith",
  "email": "john.smith@example.com",
  "email_status": "validated",
  "job_title": "VP of Marketing",
  "contact_linkedin_url": "https://linkedin.com/in/johnsmith",
  "contact_full_name": "John Smith",
  "contact_headline": "VP of Marketing at Example Corp",
  "City": "San Francisco",
  "State": "CA",
  "Country": "United States",
  "contact_postal_code": "94102",
  "contact_street_address": "123 Main St",
  "Address": "123 Main St, San Francisco, CA 94102",
  "Timezone": "America/Los_Angeles",
  "contact_photo_url": "https://...",
  "contact_twitter_url": "https://twitter.com/johnsmith",
  "contact_facebook_url": "https://facebook.com/johnsmith",
  "contact_github_url": "https://github.com/johnsmith",
  "company_name": "Example Corp",
  "company_primary_domain": "example.com",
  "company_website_url": "https://example.com",
  "company_industry": "Computer Software",
  "company_founded_year": "2010",
  "company_phone_number": "+1-415-555-1234",
  "company_twitter_url": "https://twitter.com/examplecorp",
  "company_facebook_url": "https://facebook.com/examplecorp",
  "company_linkedin_url": "https://linkedin.com/company/examplecorp",
  "company_logo_url": "https://...",
  "seniority_level": "C-Level",
  "departments": "Sales",
  "subdepartments": "Enterprise Sales",
  "job_functions": "Sales",
  "pain_points": "Scaling customer acquisition...",
  "ideal_customer_profile": "B2B SaaS companies with...",
  "stock_exchange": "NASDAQ",
  "stock_symbol": "EXMP",
  "headcount_growth_6mo": "5%",
  "headcount_growth_12mo": "12%",
  "headcount_growth_24mo": "25%",
  "naics_codes": "511210",
  "sic_codes": "7372",
  "company_languages": "en,es,fr",
  "email_confidence_score": "95"
}
```

## Miscellaneous

- **Support**: Open a ticket with your Run ID for same-day fixes & compensation.
- **API Usage**: See [Apify API docs](https://docs.apify.com/api/v2) for running via API.

**Leads Finder Code Flow:** We start by taking the filters needed input, either through the URL or filter selection (Coming Soon!), we then fetch results of the filters combined from the parameters inputted via public databases, we then continue to enrich email using linkedin and the remaning emails that are not found are passed to a email finder service. Every step is made to ensure customer satisfaction, we made sure to not trade cost for quality, delivering the best lead finders made for its users.

## Builds & Updates

Version 1.0.17 - Increased supported countries from 25 to 77+ and major tweaks implemented with the goal to cut speed & cost.

---

**Made with ❤️ for sales teams, lead generators, and growth professionals**