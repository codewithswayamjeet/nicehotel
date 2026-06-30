# Vercel Deployment Guide

This guide explains how to deploy the Nice Hotel & Restaurant booking platform to Vercel.

## Prerequisites

- Vercel account (free at https://vercel.com/signup)
- GitHub account connected to Vercel
- Project pushed to GitHub (already done: https://github.com/codewithswayamjeet/nicehotel)

## Method 1: Deploy via Vercel Dashboard (Recommended)

### Step 1: Import Project

1. Go to https://vercel.com/dashboard
2. Click **"Add New..."** → **"Project"**
3. Click **"Import Git Repository"**
4. Select `codewithswayamjeet/nicehotel`
5. Click **"Import"**

### Step 2: Configure Project

**Framework Preset**: Select **"Other"** (TanStack Start is not a preset)

**Build Settings**:
- **Build Command**: `npm run build`
- **Output Directory**: `.vercel/output`
- **Install Command**: `npm install`

**Environment Variables** (add all from `.env`):

```bash
# Supabase Configuration
SUPABASE_PROJECT_ID="epzfiwshtokyfkcnotih"
SUPABASE_PUBLISHABLE_KEY="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImVwemZpd3NodG9reWZrY25vdGloIiwicm9sZSI6ImFub24iLCJpYXQiOjE3ODI4MDc3MzQsImV4cCI6MjA5ODM4MzczNH0.SH-cPIiTSlS_DlPXsdseQot-wooTJTs2cpF3RT_ay8Y"
SUPABASE_URL="https://epzfiwshtokyfkcnotih.supabase.co"
VITE_SUPABASE_PROJECT_ID="epzfiwshtokyfkcnotih"
VITE_SUPABASE_PUBLISHABLE_KEY="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImVwemZpd3NodG9reWZrY25vdGloIiwicm9sZSI6ImFub24iLCJpYXQiOjE3ODI4MDc3MzQsImV4cCI6MjA5ODM4MzczNH0.SH-cPIiTSlS_DlPXsdseQot-wooTJTs2cpF3RT_ay8Y"
VITE_SUPABASE_URL="https://epzfiwshtokyfkcnotih.supabase.co"

# Email Configuration (Gmail SMTP)
SMTP_HOST="smtp.gmail.com"
SMTP_PORT="465"
SMTP_USER="your-gmail-address@gmail.com"
SMTP_PASS="your-gmail-app-password"
FROM_EMAIL="your-gmail-address@gmail.com"
FROM_NAME="Nice Hotel & Restaurant"
ADMIN_EMAIL="admin@example.com"
HOTEL_NAME="Nice Hotel & Restaurant"

# Admin Security
ADMIN_PASSWORD="your-secure-admin-password"
SESSION_SECRET="your-random-session-secret-key"
```

**Important**: Replace placeholder values with actual credentials before deploying.

### Step 3: Deploy

1. Click **"Deploy"**
2. Wait for build to complete (~2-3 minutes)
3. Your site will be live at `https://your-project.vercel.app`

## Method 2: Deploy via Vercel CLI

### Step 1: Install Vercel CLI

```bash
npm install -g vercel
```

### Step 2: Login

```bash
vercel login
```

### Step 3: Deploy

```bash
cd c:\Users\nanda\Downloads\nice-digital-elegance-main\nice-digital-elegance-main
vercel
```

Follow the prompts:
- **Set up and deploy?** → `Y`
- **Which scope?** → Select your account
- **Link to existing project?** → `N`
- **Project name** → `nicehotel`
- **Directory** → `./`
- **Override settings?** → `N`

### Step 4: Add Environment Variables

```bash
vercel env add SUPABASE_PROJECT_ID
vercel env add SUPABASE_PUBLISHABLE_KEY
vercel env add SUPABASE_URL
vercel env add VITE_SUPABASE_PROJECT_ID
vercel env add VITE_SUPABASE_PUBLISHABLE_KEY
vercel env add VITE_SUPABASE_URL
vercel env add SMTP_HOST
vercel env add SMTP_PORT
vercel env add SMTP_USER
vercel env add SMTP_PASS
vercel env add FROM_EMAIL
vercel env add FROM_NAME
vercel env add ADMIN_EMAIL
vercel env add HOTEL_NAME
vercel env add ADMIN_PASSWORD
vercel env add SESSION_SECRET
```

For each variable, select **"Production"** when prompted.

### Step 5: Redeploy

```bash
vercel --prod
```

## Method 3: Automatic Deployments from GitHub

After the first deployment, Vercel will automatically deploy on every push to the `main` branch.

### Configure Branch Settings

1. Go to your project on Vercel Dashboard
2. Navigate to **Settings** → **Git**
3. Set **"Production Branch"** to `main`
4. Enable **"Automatic Deployments"**

Now every push to GitHub will trigger a deployment.

## Important Notes

### Email System on Vercel

The email system uses `worker-mailer` which is compatible with Vercel's Edge Functions. However, Gmail SMTP may have limitations on Vercel:

**Option 1: Use worker-mailer (Current)**
- Works with Vercel Edge Functions
- May have occasional connection issues
- Good for development/low volume

**Option 2: Use Vercel Postmark (Recommended for Production)**
- More reliable for production
- Better deliverability
- Higher sending limits
- Requires Postmark account

To switch to Postmark, update `src/lib/email.server.ts` to use Postmark API instead of SMTP.

### Environment Variables

**Never commit secrets to Git**. The `.env` file is in `.gitignore` for this reason. Always add secrets via Vercel Dashboard or CLI.

### Supabase

Your Supabase credentials are already configured. Ensure your Supabase project allows connections from Vercel's domains.

### Custom Domain

To use a custom domain:

1. Go to Vercel Dashboard → **Settings** → **Domains**
2. Click **"Add Domain"**
3. Enter your domain (e.g., `nicehotelandrestaurant.com`)
4. Follow DNS configuration instructions

## Troubleshooting

### Build Fails

**Error**: "Module not found"
- Run `npm install` locally
- Ensure all dependencies are in `package.json`

**Error**: "Environment variable missing"
- Add all required environment variables in Vercel Dashboard
- Check variable names match exactly (case-sensitive)

### Email Not Sending

**Error**: "SMTP connection failed"
- Verify Gmail app password is correct
- Check SMTP credentials
- Consider switching to Postmark for production

### Database Connection Issues

**Error**: "Supabase connection failed"
- Verify Supabase URL and keys
- Check Supabase project is active
- Ensure IP restrictions allow Vercel (or set to allow all)

### 404 Errors

**Issue**: Routes not found
- Ensure `vercel.json` is configured correctly
- Check build output directory
- Verify Nitro preset is set to `vercel`

## Production Checklist

Before deploying to production:

- [ ] Update all placeholder environment variables
- [ ] Generate secure `ADMIN_PASSWORD` and `SESSION_SECRET`
- [ ] Generate Gmail app password for SMTP
- [ ] Test email functionality locally
- [ ] Verify Supabase migrations are applied
- [ ] Test booking flow end-to-end
- [ ] Test admin dashboard access
- [ ] Configure custom domain (optional)
- [ ] Set up error monitoring (optional)
- [ ] Enable analytics (optional)

## Monitoring

After deployment:

- **Vercel Dashboard**: Monitor build logs and deployment status
- **Vercel Analytics**: Track page views and performance
- **Supabase Dashboard**: Monitor database queries and email logs
- **Admin Email Center**: Monitor email delivery status at `/admin/emails`

## Cost

- **Vercel**: Free tier includes:
  - 100GB bandwidth/month
  - Unlimited deployments
  - Edge Functions
  - SSL certificates

- **Supabase**: Free tier includes:
  - 500MB database
  - 1GB file storage
  - 2GB bandwidth/month
  - 50,000 API requests/month

- **Gmail SMTP**: Free (500 emails/day for personal accounts)

## Support

For deployment issues:
1. Check Vercel build logs
2. Review environment variables
3. Check browser console for client errors
4. Verify Supabase connection
5. Review EMAIL_SETUP.md for email configuration
