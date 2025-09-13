# Crypto Watcher – Multi-Coin Monitoring with Alerts  

## 🗂 Category  
Finance / Automation  

## 📸 Thumbnail  
<img width="1920" height="1080" alt="crypto automation" src="https://github.com/user-attachments/assets/2aca79bd-ba7c-4869-b855-aaa39e21b923" />


## 📘 Description  
This automation monitors live cryptocurrency prices using the CoinGecko API. It tracks multiple coins in real-time, applies alerting logic (e.g., price change thresholds), logs data to Google Sheets for trend tracking, and sends instant notifications via Telegram. A bonus Lovable dashboard displays live metrics and alerts for easy visualization.  

## ⚙️ How It Works  
- **Trigger:** Webhook (can be invoked manually or scheduled via cron).  
- **Action:** HTTP request to CoinGecko API (dynamic via Iterator for multiple coins).  
- **Filter & Logic:** Detects significant price movements, market cap changes, etc.  
- **Outputs:**  
  - Logs data into Google Sheets.  
  - Sends Telegram notifications with coin details.  
  - Updates Lovable dashboard with live market data.  

## 🧰 Tools Required  
- Make.com (Integromat)  
- CoinGecko API (public, no auth required)  
- Google Sheets  
- Telegram Bot API  
- Lovable (for UI dashboard, optional)  

## 📏 Size of Project  
Medium (6–8 modules in Make scenario)  

## 🔐 Setup Requirements  
- Create a Make.com account and set up a scenario.  
- Get a Telegram bot token via BotFather and your chat ID.  
- Google Sheets linked to Make.com.  
- Lovable account (optional, for dashboard).  

## ⏱ Deployment Time  
3–5 hours (basic setup with 2–3 coins and Telegram alerts).  

## 💰 Value Proposition  
- Eliminates manual crypto price checking.  
- Ensures instant alerts for actionable trading decisions.  
- Provides a live dashboard for monitoring multiple assets at once.  

## 🎥 Demo Video  
Coming soon

## ⚠️ Limitations  
- CoinGecko API has rate limits (10–50 calls/minute).  
- Telegram setup requires correct chat ID mapping.  
- Lovable UI is optional but adds complexity.  

## 🧪 Testimonials / Use Cases  
- Used by individual traders to track portfolios.  
- Adaptable for fintech/DeFi dashboards.  
- Teachable automation for learning webhooks, APIs, and dashboards.  

## 📈 Estimated ROI  
- Saves ~5 hrs/month in manual tracking (~$100/month in effort).  
- Potential trading opportunity gain depends on market movement.  

## 🧾 Version & Updates  
- **v1.0** – Initial release: Bitcoin-only monitoring.  
- **v1.1** – Multi-coin support via Iterator.  
- **v1.2** – Telegram alerts + Google Sheets logging.  

## 🔗 Blueprint Link  
[Download Blueprint Here](https://drive.google.com/file/d/1rl3h8UaND8TvrPb2IWvfBiqzRRG8NaLJ/view?usp=sharing)  
