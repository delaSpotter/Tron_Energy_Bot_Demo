# Environment Variables Setup Guide

## Overview

This project requires environment variables to be configured in a `.env` file. This document explains all required and optional environment variables.

---

## Required Environment Variables

### 1. Telegram Bot Configuration

#### `TELEGRAM_TOKEN` (Required)
- **Description**: Your Telegram Bot Token
- **How to get**: 
  1. Search for `@BotFather` in Telegram
  2. Send `/newbot` command
  3. Follow the instructions to create a bot
  4. BotFather will provide a token like: `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`
- **Example**: `TELEGRAM_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz`

#### `ADMIN_CHAT_ID` (Required)
- **Description**: Admin Telegram Chat ID for receiving system alerts
- **How to get**:
  1. Search for `@userinfobot` in Telegram
  2. Send any message to the bot
  3. It will return your Chat ID (a number like `123456789`)
- **Example**: `ADMIN_CHAT_ID=123456789`

#### `WEBHOOK_URL` (Optional)
- **Description**: Webhook URL if using webhook mode
- **Note**: Leave empty or comment out to use polling mode
- **Example**: `WEBHOOK_URL=https://your-domain.com/webhook`
- **Or**: `# WEBHOOK_URL=` (commented = polling mode)

---

### 2. Tron Network Configuration

#### `TRONGRID_API_KEY` (Required)
- **Description**: TronGrid API Key for accessing Tron blockchain data
- **How to get**:
  1. Visit https://www.trongrid.io/
  2. Register and login
  3. Create an API Key in the Dashboard
  4. **Recommendation**: Use a paid API Key for better performance and stability
- **Example**: `TRONGRID_API_KEY=your_api_key_here`

#### `TRON_NETWORK` (Required)
- **Description**: Tron network mode
- **Options**: 
  - `mainnet` - Main network (production)
  - `testnet` - Test network (development)
- **Default**: `mainnet`
- **Example**: `TRON_NETWORK=mainnet`

#### `TRON_TESTNET_ENDPOINT` (Optional)
- **Description**: Testnet endpoint (only used when `TRON_NETWORK=testnet`)
- **Default**: `https://api.shasta.trongrid.io`
- **Note**: Can be left empty or commented if using mainnet
- **Example**: `TRON_TESTNET_ENDPOINT=https://api.shasta.trongrid.io`

---

### 3. Payment Addresses (Tron Wallet Addresses)

All payment addresses must be valid Tron mainnet addresses (Base58 format).

#### `SPECIAL_OFFER_ADDRESS` (Required)
- **Description**: Receiving address for special offer energy orders
- **Example**: `SPECIAL_OFFER_ADDRESS=TYourTronAddressHere123456789`

#### `TRX_EXCHANGE_ADDRESS` (Required)
- **Description**: Receiving address for TRX exchange orders
- **Example**: `TRX_EXCHANGE_ADDRESS=TYourTronAddressHere123456789`

#### `ENERGY_FLASH_ADDRESS` (Required)
- **Description**: Receiving address for flash energy orders
- **Example**: `ENERGY_FLASH_ADDRESS=TYourTronAddressHere123456789`

#### `ENERGY_STANDARD_ADDRESS` (Required)
- **Description**: Receiving address for standard energy orders
- **Example**: `ENERGY_STANDARD_ADDRESS=TYourTronAddressHere123456789`

#### `ENERGY_SMART_ADDRESS` (Required)
- **Description**: Receiving address for smart TRX orders
- **Example**: `ENERGY_SMART_ADDRESS=TYourTronAddressHere123456789`

**Note**: These addresses can be the same or different, depending on your business needs.

---

### 4. Price Configuration

All prices are in TRX or USDT units.

#### `SPECIAL_OFFER_PRICE` (Required)
- **Description**: Special offer energy price (in TRX)
- **Example**: `SPECIAL_OFFER_PRICE=10.5`

#### `TRX_EXCHANGE_PRICE` (Required)
- **Description**: TRX exchange price (in TRX)
- **Example**: `TRX_EXCHANGE_PRICE=1.2`

#### `ENERGY_FLASH_PRICE` (Required)
- **Description**: Flash energy price (in TRX)
- **Example**: `ENERGY_FLASH_PRICE=15.0`

#### `ENERGY_STANDARD_PRICE` (Required)
- **Description**: Standard energy price (in TRX)
- **Example**: `ENERGY_STANDARD_PRICE=12.0`

#### `ENERGY_SMART_PRICE` (Required)
- **Description**: Smart TRX price (in TRX)
- **Example**: `ENERGY_SMART_PRICE=8.5`

#### `ENERGY_SMART_PRICE_USDT` (Required)
- **Description**: Smart TRX price (in USDT)
- **Example**: `ENERGY_SMART_PRICE_USDT=1.2`

---

### 5. Kuaizu.io API Configuration

#### `KUAZU_API_KEY` (Required)
- **Description**: Kuaizu.io API Key for energy distribution
- **How to get**: 
  1. Visit https://kuaizu.io
  2. Register and login
  3. Get API Key from API settings
- **Example**: `KUAZU_API_KEY=your_kuaizu_api_key_here`

#### `KUAZU_BALANCE_THRESHOLD` (Optional)
- **Description**: Kuaizu.io account balance alert threshold (in TRX)
- **Default**: `20.0`
- **Description**: System will notify admin when balance falls below this value
- **Example**: `KUAZU_BALANCE_THRESHOLD=20.0`

---

### 6. Database Configuration

#### `MONGO_URI` (Required)
- **Description**: MongoDB connection string
- **Format**:
  - Local MongoDB: `mongodb://username:password@host:port/database_name`
  - MongoDB Atlas: `mongodb+srv://username:password@cluster.mongodb.net/database_name`
- **Examples**:
  - Local: `MONGO_URI=mongodb://localhost:27017/tron_energy_bot`
  - Atlas: `MONGO_URI=mongodb+srv://user:pass@cluster.mongodb.net/tron_energy_bot`

---

### 7. Customer Service Configuration

#### `CUSTOMER_SERVICE_URL` (Required)
- **Description**: Customer service link or contact information
- **Example**: `CUSTOMER_SERVICE_URL=https://t.me/your_customer_service`
- **Or**: `CUSTOMER_SERVICE_URL=@your_customer_service_username`

---

## Quick Setup Steps

### Step 1: Create `.env` file

**Windows PowerShell:**
```powershell
New-Item -Path .env -ItemType File
```

**Linux/Mac:**
```bash
touch .env
```

### Step 2: Add environment variables

Open `.env` file and add all required variables. Use the template below:

```env
# Telegram Bot Configuration
TELEGRAM_TOKEN=your_telegram_bot_token_here
ADMIN_CHAT_ID=your_admin_chat_id_here
# WEBHOOK_URL=https://your-domain.com/webhook

# Tron Network Configuration
TRONGRID_API_KEY=your_trongrid_api_key_here
TRON_NETWORK=mainnet
# TRON_TESTNET_ENDPOINT=https://api.shasta.trongrid.io

# Payment Addresses
SPECIAL_OFFER_ADDRESS=your_tron_address_here
TRX_EXCHANGE_ADDRESS=your_tron_address_here
ENERGY_FLASH_ADDRESS=your_tron_address_here
ENERGY_STANDARD_ADDRESS=your_tron_address_here
ENERGY_SMART_ADDRESS=your_tron_address_here

# Price Configuration
SPECIAL_OFFER_PRICE=0.0
TRX_EXCHANGE_PRICE=0.0
ENERGY_FLASH_PRICE=0.0
ENERGY_STANDARD_PRICE=0.0
ENERGY_SMART_PRICE=0.0
ENERGY_SMART_PRICE_USDT=0.0

# Kuaizu.io API Configuration
KUAZU_API_KEY=your_kuaizu_api_key_here
KUAZU_BALANCE_THRESHOLD=20.0

# Database Configuration
MONGO_URI=mongodb://localhost:27017/tron_energy_bot

# Customer Service Configuration
CUSTOMER_SERVICE_URL=https://t.me/your_customer_service
```

### Step 3: Install dependencies

```bash
# Create virtual environment
python -m venv .venv

# Activate virtual environment
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Windows CMD:
.venv\Scripts\activate.bat
# Linux/Mac:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Step 4: Start the application

```bash
# Development mode (with auto-reload)
uvicorn main:app --reload

# Production mode
uvicorn main:app --host 0.0.0.0 --port 8000
```

---

## Configuration Checklist

Before starting the application, verify:

- [ ] `.env` file created
- [ ] `TELEGRAM_TOKEN` filled in
- [ ] `ADMIN_CHAT_ID` filled in
- [ ] `TRONGRID_API_KEY` filled in
- [ ] `TRON_NETWORK` set (mainnet or testnet)
- [ ] All 5 payment addresses filled in
- [ ] All 6 prices filled in (not 0.0)
- [ ] `KUAZU_API_KEY` filled in
- [ ] `MONGO_URI` filled in and MongoDB service running
- [ ] `CUSTOMER_SERVICE_URL` filled in

---

## Important Notes

1. **Security**: 
   - `.env` file contains sensitive information
   - **DO NOT** commit `.env` to Git repository
   - Ensure `.env` is in `.gitignore`

2. **Testnet vs Mainnet**:
   - Use `TRON_NETWORK=testnet` for development/testing
   - Use `TRON_NETWORK=mainnet` for production
   - **Note**: Kuaizu.io only supports mainnet, energy distribution will be skipped in testnet mode

3. **API Key Limits**:
   - Free TronGrid API Key has rate limits, paid version recommended
   - Kuaizu.io API Key requires valid account balance

4. **Database**:
   - Ensure MongoDB service is running
   - For remote database, ensure network connectivity

---

## Common Issues

### Q: How to get Telegram Bot Token?
A: Search for `@BotFather` in Telegram, send `/newbot` command to create a bot.

### Q: How to get Chat ID?
A: Search for `@userinfobot` in Telegram, send a message to get your Chat ID.

### Q: Testnet or Mainnet?
A: Use testnet for development, mainnet for production. Note: Kuaizu.io only supports mainnet.

### Q: Can I use the same address for all payment addresses?
A: Yes, but using different addresses is recommended for better management.

### Q: MongoDB connection failed?
A: Check if MongoDB service is running, verify connection string format, check network connectivity.

---

## Summary

**Total Required Variables: 20**
- 3 Telegram Bot variables
- 2-3 Tron Network variables
- 5 Payment Address variables
- 6 Price variables
- 2 Kuaizu.io variables
- 1 Database variable
- 1 Customer Service variable

Fill in all required values in your `.env` file, then you're ready to test!

