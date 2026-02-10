# Kadak Junction POS System - Deployment Guide

## 🚀 Deploy to Render (Free Tier)

### Method 1: Using GitHub (Recommended)

1. **Create a GitHub Repository**
   - Go to [GitHub](https://github.com) and create a new repository
   - Name it something like `kadak-chai-pos`
   - Don't initialize with README (we already have files)

2. **Upload Files to GitHub**
   - Upload all files from this folder to your repository:
     - `index.html`
     - `package.json`
     - `README.md`

3. **Deploy on Render**
   - Go to [Render Dashboard](https://dashboard.render.com)
   - Click **"New +"** → **"Web Service"**
   - Connect your GitHub repository
   - Configure:
     - **Name:** `kadak-chai-pos` (or any name you prefer)
     - **Environment:** `Node`
     - **Build Command:** `npm install`
     - **Start Command:** `npm start`
     - **Plan:** Free
   - Click **"Create Web Service"**

4. **Access Your App**
   - Once deployed, you'll get a URL like: `https://kadak-chai-pos.onrender.com`
   - Your POS system is now live!

---

### Method 2: Static Site (Even Simpler)

1. **Create GitHub Repository** (same as above)

2. **Upload Files**
   - Upload only `index.html` to your repository

3. **Deploy on Render**
   - Go to [Render Dashboard](https://dashboard.render.com)
   - Click **"New +"** → **"Static Site"**
   - Connect your GitHub repository
   - Configure:
     - **Name:** `kadak-chai-pos`
     - **Build Command:** (leave empty)
     - **Publish Directory:** `.` (current directory)
     - **Plan:** Free
   - Click **"Create Static Site"**

---

## 📋 Important Notes

### Data Storage
- All data is stored in **browser localStorage**
- Data persists only on the device/browser being used
- **Data will NOT sync** across different devices or browsers
- Clearing browser data will delete all records

### Backup & Restore
- Use the **Backup & Restore** tab in the app to:
  - Download data as JSON file
  - Restore from backup file
- **Recommended:** Take regular backups, especially before updates

### Login Credentials (Default)
The system comes with pre-configured staff accounts:

| Name | Role | Password |
|------|------|----------|
| Admin | Manager | admin123 |
| Rahul | Waiter | waiter123 |
| Priya | Cashier | cashier123 |

**⚠️ IMPORTANT:** Change these passwords after deployment for security!

### Features
- ✅ Table management (10 tables)
- ✅ Menu with 18+ items (chai varieties, snacks, beverages)
- ✅ Billing with GST calculation
- ✅ Customer details (name, phone)
- ✅ Sales reports (daily, monthly)
- ✅ Inventory tracking
- ✅ Staff management
- ✅ Receipt printing
- ✅ Backup & restore

---

## 🔧 Customization

### Menu Items
Edit the `menuItems` array in `index.html` (around line 700):
```javascript
const menuItems = {
    'Kadak Chai': { price: 20, category: 'Chai' },
    // Add more items here
};
```

### Number of Tables
Change the table count by modifying the loop in the table generation section (around line 1200).

### GST Rate
Modify the GST calculation in the billing section (currently 18%):
```javascript
const gst = Math.round(subtotal * 0.18);
```

---

## 🆘 Troubleshooting

### App not loading?
- Check browser console for errors (F12)
- Ensure you're using a modern browser (Chrome, Firefox, Edge)
- Clear browser cache and reload

### Data lost?
- Check if you have a backup file
- Use the Restore feature in Backup & Restore tab
- Data is browser-specific, check if you're using the same browser/device

### Can't login?
- Use default credentials listed above
- Check if JavaScript is enabled
- Try in incognito/private mode to rule out extension conflicts

---

## 📱 Mobile Access

The app is fully responsive! Access from:
- Desktop browsers
- Tablets
- Mobile phones

Just visit your Render URL from any device.

---

## 🔒 Security Recommendations

1. **Change default passwords** immediately
2. **Use HTTPS** (Render provides this automatically)
3. **Take regular backups** of your data
4. **Don't share** your Render URL publicly if it contains sensitive data
5. For production use, consider adding:
   - Stronger authentication
   - Backend database
   - User session management

---

## 📊 Upgrading to Database (Future)

For multi-device access and data persistence, you'll need:
- Backend (Node.js/Express)
- Database (MongoDB, PostgreSQL)
- API endpoints for CRUD operations

This would require a more complex setup than the current localStorage approach.

---

## 💰 Render Free Tier Limitations

- App sleeps after 15 minutes of inactivity
- 750 hours/month (enough for personal use)
- Spins up within 30 seconds when accessed
- No credit card required

---

## 📞 Support

For issues with:
- **Render deployment:** Check [Render Docs](https://render.com/docs)
- **App functionality:** Review the code in `index.html`
- **Customization:** Edit the HTML/CSS/JavaScript sections

---

## 📄 License

MIT License - Feel free to modify and use for your business!

---

**Happy Billing! ☕**
