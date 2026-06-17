[Facebook Account Suggestions Scraper](https://apify.com/saswave/facebook-account-suggestions-scraper?fpr=data)

## Facebook Account Suggestions Scraper (META Advertiser Discovery)

Discover Facebook and Instagram advertiser accounts programmatically using keywords, business names, or usernames.

This Apify actor generates advertiser suggestions from Meta based on search inputs and returns structured Facebook Page and Instagram Account data

Perfect for ad intelligence, brand discovery, competitive analysis, and outreach research.

## ✅ What this actor does

This scraper finds advertiser accounts at scale from Meta platforms and extracts structured information about each suggestion:

### 📘 Facebook Page Data

Facebook Page name

Page ID & username

Category (business type)

Page image (profile picture / logo)

Follower / like count

Verification status (blue check, etc.)

Page status (active / deleted)

Country (if available)

### 📷 Instagram Account Data

Instagram username

Follower count

Verification badge

Instagram availability

### 🔍 Search Context (Included in Output)

Input keyword used for discovery

Requested ad type

Country targeting

## 🔍 How it works

Provide a search keyword, Instagram username, or Facebook page name

Actor queries Meta advertiser discovery endpoints

Suggested accounts are returned

Each result includes combined Facebook + Instagram metadata

## OUTPUT

```
{
  "category": "Entreprise",
  "image_uri": "https://scontent-atl3-3.xx.fbcdn.net/v/t39.30808-1/472320593_1146967556988344_643418484703014341_n.jpg?stp=dst-jpg_s200x200_tt6&_nc_cat=1&ccb=1-7&_nc_sid=418b77&_nc_ohc=NVctvpg-260Q7kNvwEhYZlw&_nc_oc=Admt3iM9S1DBwChtWbqhvl8zZuFsbvBNvMSaYSARrxLyZWWyo4a1EAdKp3mzQe3SCiE&_nc_zt=24&_nc_ht=scontent-atl3-3.xx&_nc_gid=W9xQzuU5HyKggPBAHO-ofA&oh=00_AffuO-AZ0iXxVcjsQ4iOc8940CODT73UaX2CGZLC_XQqmA&oe=6906B5AE",
  "likes": 25442688,
  "verification": "BLUE_VERIFIED",
  "name": "Louis Vuitton",
  "country": null,
  "entity_type": "PERSON_PROFILE",
  "ig_username": "louisvuitton",
  "ig_followers": 55916715,
  "ig_verification": true,
  "fb_id": "215138065124",
  "fb_username": "LouisVuitton",
  "fb_page_is_deleted": false,
  "input_keywords": "vuitton",
  "input_ad_type": "ALL",
  "input_country": "ALL"
}
```

## 🧠 Use cases

Ideal for:

📈 Ad market research

🏷 Brand discovery

🔍 Competitor advertising analysis

🤖 Automated lead generation

📊 Influencer research

💡 Facebook & Instagram marketing intelligence

📂 Enriching internal CRM datasets

## 🚀 Benefits

No manual searching on Meta Ads Library

Works at scale with automation

Fast discovery by keyword or account name

Structured unified output (FB + IG)

Ideal for SEO, ads, and growth teams

## 🔒 Compliance & Legal Notice

This actor only fetches public advertiser information. The user is responsible for compliance with Meta’s Terms of Service and local data protection laws (GDPR, etc.).

## 🛟 SUPPORT

Share your runs with the developer team and create issues on error to help us improve actor quality.

You might discover edge case we didn't test yet

We stay available anytime