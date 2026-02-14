# Quick Start Guide

Get Mobile Bill Splitter running in 5 minutes!

---

## 🎯 For End Users

### Step 1: Sign Up for an Account

1. **Visit the application** at your deployed URL
2. Click **"Sign Up"** button
3. Enter your information:
   - **Email address** (must be valid)
   - **Password** (minimum 6 characters)
4. Click **"Create Account"**
5. You'll be automatically signed in and redirected to the dashboard

> 💡 **Tip:** Your password is securely hashed using industry-standard encryption. We never store plain-text passwords.

> ⚠️ **Note:** Make sure to use a valid email address as you'll need it to reset your password if forgotten.

### Step 2: Add Family Members

1. **Click "Members"** in the navigation menu
2. Click the **"+ Add Member"** button
3. Fill in the member information:
   - **Name** (required) - Example: "John Doe"
   - **Email** (required) - Example: "john@example.com"
   - **Phone** (optional) - Example: "555-0100"
4. Click **"Add Member"**
5. Repeat for all family members

> ⚠️ **Important:** Each member's email must be unique. You cannot add the same email address twice.

> 💡 **Tip:** Add all members before creating your first statement to avoid having to edit it later.

**Example Members:**
```
Name: John Doe
Email: john@example.com
Phone: 555-0100

Name: Jane Doe
Email: jane@example.com
Phone: 555-0101

Name: Bob Smith
Email: bob@example.com
Phone: (leave blank)
```

### Step 3: Create Your First Statement

1. **Go to "Dashboard"** (home page)
2. Click **"+ Create New Statement"** button
3. **Select the billing period:**
   - Choose **Month** (January, February, etc.)
   - Choose **Year** (2024, 2025, etc.)

4. **Enter the total bill information:**
   - **Total Bill Amount** - The grand total from your mobile carrier
     - Example: $250.00
   - **Total Tax Amount** - All taxes combined
     - Example: $25.00
   - **Total Credits/Discounts** - Any promotions or discounts
     - Example: $10.00

5. **Enter charges for each member:**
   
   For each family member, enter:
   - **Data Charges** - Plan costs, data usage fees
     - Example: John's line costs $50.00
   - **Device Charges** - Phone installment payments
     - Example: John's iPhone payment is $30.00

6. **Review the calculations:**
   - Tax is automatically split evenly among all members
   - Credits are automatically split evenly among all members
   - Each member's total is calculated and displayed

7. **Save the statement:**
   - Click **"Save as Draft"** to save without sending emails
   - Click **"Save & Send"** to save and immediately send email notifications

### Understanding the Calculations

**How it works:**

The system automatically calculates each member's share using this formula:
```
Member Total = Data Charges + Device Charges + Tax Share - Credit Share
```

**Example with 3 members:**

**Bill Totals:**
- Total Bill: $300.00
- Total Tax: $30.00
- Total Credits: $15.00

**Per Member:**
- Tax Share: $30.00 ÷ 3 = $10.00 per person
- Credit Share: $15.00 ÷ 3 = $5.00 per person

**Individual Calculations:**

| Member | Data | Device | Tax | Credits | **Total** |
|--------|------|--------|-----|---------|-----------|
| John | $50 | $30 | +$10 | -$5 | **$85.00** |
| Jane | $45 | $25 | +$10 | -$5 | **$75.00** |
| Bob | $60 | $20 | +$10 | -$5 | **$85.00** |
| **Sum** | $155 | $75 | $30 | -$15 | **$245.00** ✅ |

> ✅ **Verification:** The sum of all member totals ($245) equals: Total Bill ($300) - Total Credits ($15) - Base Charges ($155 + $75 = $230) = Balance checks out!

### Step 4: Verify Email Notifications

If you clicked "Save & Send", each member will receive an email with:

**Email Contents:**
- Personalized greeting with their name
- Breakdown of their charges:
  - Data/Plan charges
  - Device charges
  - Their share of tax
  - Their share of credits
- **Total amount due** (highlighted)
- Professional formatting

**What to check:**
1. Check your own email inbox (you're a member too!)
2. Ask other members to check their inboxes
3. Remind them to check **spam/junk folders** if not in inbox
4. In the app, you'll see a ✅ next to statements where emails were sent

> 💡 **Tip:** If emails aren't arriving, check:
> - Member email addresses are correct
> - SendGrid is properly configured
> - Check Firebase Functions logs for errors

### Step 5: View Statement History

1. Go to **"Dashboard"** or **"Statements"** page
2. View all past statements sorted by date (newest first)
3. Click on any statement to see:
   - All member breakdowns
   - Total amounts
   - Email notification status
   - Date created

---

## 💻 For Developers

### Prerequisites

Before you begin, ensure you have:
```bash
# Check versions
node --version    # Should be 18.x or higher
npm --version     # Should be 9.x or higher
git --version     # Any recent version
```

**Required Accounts:**
- GitHub account (to clone repository)
- Firebase account (for backend services)
- SendGrid account (for email notifications)

### Quick Installation

**1. Clone the Repository**
```bash
# Clone the repo
git clone https://github.com/yourusername/mobile-bill-splitter.git

# Navigate into directory
cd mobile-bill-splitter

# Install dependencies (this may take 2-3 minutes)
npm install
```

**2. Configure Environment Variables**

Create a `.env.local` file in the project root:
```bash
# Create the file
touch .env.local
```

Add your Firebase configuration:
```bash
# Firebase Configuration
VITE_FIREBASE_API_KEY=your_api_key_here
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

> ⚠️ **Important:** Get these values from [Firebase Console](https://console.firebase.google.com) → Project Settings → Your apps → Web app

**3. Start Development Server**
```bash
# Start the app
npm run dev

# You should see:
# ➜  Local:   http://localhost:5173/
```

**4. Open in Browser**

Visit `http://localhost:5173` and you should see the login page!

### Project Structure
```
mobile-bill-splitter/
├── src/
│   ├── components/       # React components
│   │   ├── auth/        # Login, signup
│   │   ├── dashboard/   # Main dashboard
│   │   ├── members/     # Member management
│   │   └── statements/  # Statement creation
│   ├── hooks/           # Custom React hooks
│   ├── lib/            # Firebase config
│   └── utils/          # Helper functions
├── functions/          # Firebase Cloud Functions
├── public/            # Static assets
├── .env.local        # Your config (don't commit!)
└── package.json      # Dependencies
```

### Common Development Tasks

**Run tests:**
```bash
npm run test
```

**Build for production:**
```bash
npm run build
```

**Preview production build:**
```bash
npm run preview
```

**Lint code:**
```bash
npm run lint
```

---

## 🎓 Next Steps

### For End Users
- Read the complete [User Guide](User-Guide) for detailed instructions
- Check out the [FAQ](FAQ) for common questions
- Learn about [best practices](User-Guide#best-practices)

### For Developers
- Follow the complete [Installation Guide](Installation-Guide) for full setup
- Understand the [System Architecture](System-Architecture)
- Explore the [API Reference](API-Authentication)
- Read the [SDLC Plan](SDLC-Plan) for development workflow
- Review [Testing Strategy](Testing-Strategy)

### For Administrators
- Set up [Firebase project](Installation-Guide#firebase-setup)
- Configure [SendGrid](Installation-Guide#sendgrid-setup)
- Deploy to production using [Deployment Guide](Deployment-Guide)

---

## 🆘 Need Help?

- **Getting Started Issues:** Check [FAQ](FAQ)
- **Technical Problems:** See [Installation Guide troubleshooting](Installation-Guide#troubleshooting)
- **Bug Reports:** [GitHub Issues](https://github.com/yourusername/mobile-bill-splitter/issues)
- **Questions:** [GitHub Discussions](https://github.com/yourusername/mobile-bill-splitter/discussions)

---

[← Back to Home](Home) | [Next: Installation Guide →](Installation-Guide)