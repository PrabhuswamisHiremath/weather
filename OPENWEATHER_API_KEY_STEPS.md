# How to Get Your OpenWeatherMap API Key

Follow these steps to get a free API key for the Weather Application.

---

## Step 1: Create an account

1. Go to: **https://home.openweathermap.org/users/sign_up**
2. Enter:
   - **Username** (choose one)
   - **Email**
   - **Password**
3. Accept the terms and click **Create Account**.

---

## Step 2: Confirm your email

1. Open the email OpenWeatherMap sent you.
2. Click the confirmation link to activate your account.

---

## Step 3: Get your API key

**Option A – From the confirmation email**  
- After confirming, OpenWeatherMap often sends another email that includes your **API key** (also called **APPID**). Copy it.

**Option B – From your account page**  
1. Sign in at: **https://home.openweathermap.org**
2. Open **API keys**: **https://home.openweathermap.org/api_keys**
3. You’ll see your default API key (or create one).
4. **Copy** the key (long string of letters and numbers).

---

## Step 4: Add the key to this project

1. Open the file **`.env`** in the project folder (`c:\weather`).
2. Find this line:
   ```
   VITE_WEATHER_API_KEY=your_api_key_here
   ```
3. Replace `your_api_key_here` with your actual API key, for example:
   ```
   VITE_WEATHER_API_KEY=a1b2c3d4e5f6789012345678abcdef12
   ```
4. Save the file.

---

## Step 5: Restart the app

1. In the terminal where the app is running, press **Ctrl+C** to stop it.
2. Run again:
   ```bash
   npm run dev
   ```
3. Open the app in your browser and search for a city — the weather should load.

---

## Notes

- **Free tier**: 1,000 API calls per day (enough for normal use).
- Keep your API key private: don’t commit `.env` or share the key.
- If you don’t see the key in email, use the **API keys** page (Step 3, Option B). New keys can take a few minutes to activate.
