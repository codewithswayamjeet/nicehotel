# Email System Setup Guide

## Overview

This hotel booking platform includes a **production-ready email notification system** using Gmail SMTP. The system is designed for edge environments and uses `worker-mailer` for compatibility with both Node.js and Cloudflare Workers.

## Architecture

- **Framework**: TanStack Start (React SSR)
- **Runtime**: Node.js with Nitro (Cloudflare Workers compatible)
- **Email Library**: `worker-mailer` (edge-compatible SMTP)
- **Database**: Supabase (email_logs table)
- **Templates**: Luxury HTML with gold accents

## Environment Variables

Add these to your `.env` file:

```bash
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

## Gmail Setup Instructions

### 1. Enable 2-Factor Authentication
- Go to https://myaccount.google.com/security
- Enable "2-Step Verification"

### 2. Generate App Password
- Go to https://myaccount.google.com/apppasswords
- Select "Mail" and "Other (Custom name)"
- Enter "Nice Hotel Booking"
- Copy the 16-character password (no spaces)
- Use this as `SMTP_PASS` in your `.env`

### 3. Update Environment Variables
Replace the placeholder values in `.env`:
- `SMTP_USER`: Your Gmail address
- `SMTP_PASS`: The 16-character app password
- `FROM_EMAIL`: Your Gmail address
- `ADMIN_EMAIL`: Admin notification email

## Email Templates

The system includes luxury HTML templates with:
- Gold accents (#bfa15a)
- Charcoal text (#2b2b2b)
- Responsive design
- Mobile-friendly layout

### Available Email Types

- `booking_confirmation` - Booking confirmation to guest
- `approved` - Booking approved notification
- `cancelled` - Booking cancellation notice
- `reminder` - Upcoming stay reminder
- `payment` - Payment receipt
- `invoice` - Invoice details
- `contact` - Contact form response
- `admin_alert` - Admin notifications
- `venue` - Venue booking request
- `restaurant` - Restaurant reservation
- `newsletter` - Newsletter campaigns
- `password_reset` - Password reset link
- `otp` - Verification codes
- `welcome` - Welcome email
- `review_request` - Post-stay review request
- `offer` - Promotional offers

## Email Service Functions

### Server Functions (src/lib/email.functions.ts)

- `sendBookingEmail()` - Send booking confirmation emails
- `sendContactEmail()` - Send contact form responses
- `sendPaymentReceiptEmail()` - Send payment receipts
- `sendVenueEnquiry()` - Send venue booking requests
- `sendEmail()` - Unified dispatcher for any email type
- `sendNewsletter()` - Send bulk newsletter campaigns

### Core Service (src/lib/email.server.ts)

- `sendEmail()` - Send single email with retry logic
- `sendEmails()` - Send batch emails

## Retry Logic

Failed emails are automatically retried:
- **Attempt 1**: Immediate
- **Attempt 2**: After 800ms
- **Attempt 3**: After 1600ms
- **Maximum**: 3 attempts

All attempts are logged to the `email_logs` table.

## Email Logging

The `email_logs` table tracks:
- `recipient` - Email address
- `subject` - Email subject line
- `type` - Email category
- `status` - pending, sent, or failed
- `retries` - Number of retry attempts
- `error_message` - Error details if failed
- `payload` - JSON data for re-rendering
- `created_at` - Timestamp
- `updated_at` - Last update timestamp

## Admin Dashboard

Access the Email Center at `/admin/emails` to:
- View all sent emails
- Filter by status (all, sent, pending, failed)
- Search by recipient, subject, or type
- Resend failed emails
- Export logs to CSV
- View delivery status and error messages

## Security Features

- **Environment Variables**: No hardcoded secrets
- **Rate Limiting**: Built-in retry limits
- **Email Validation**: Zod schema validation
- **Error Handling**: Graceful failure (never breaks booking flow)
- **Admin Protection**: Password-gated admin dashboard
- **Service Role Access**: Email logs accessed via service role only

## Testing

### Test Booking Email
```typescript
import { sendBookingEmail } from "@/lib/email.functions";

await sendBookingEmail({
  name: "John Doe",
  email: "john@example.com",
  phone: "+91 9876543210",
  checkIn: "2025-07-15",
  checkOut: "2025-07-17",
  guests: "2",
  roomType: "Deluxe Suite",
  requests: "Late check-in requested"
});
```

### Test Unified Dispatcher
```typescript
import { sendEmail } from "@/lib/email.functions";

await sendEmail({
  type: "welcome",
  to: "guest@example.com",
  data: {
    name: "John Doe",
    url: "https://nicehotelandrestaurant.online"
  }
});
```

## Troubleshooting

### Emails Not Sending
1. Verify Gmail app password is correct
2. Check SMTP credentials in `.env`
3. Ensure 2FA is enabled on Gmail account
4. Check email_logs table for error messages

### Authentication Errors
- App passwords may expire if 2FA settings change
- Regenerate app password if needed
- Verify SMTP_USER matches Gmail address

### Rate Limiting
- Gmail has daily sending limits (500/day for free accounts)
- Consider upgrading to Google Workspace for higher limits
- Monitor email_logs for rate limit errors

## Deployment Notes

The email system works with:
- **Node.js** runtime (default)
- **Cloudflare Workers** (via worker-mailer)
- **Vercel Edge Functions** (compatible)
- **Deno** (compatible)
- **Bun** (compatible)

No changes needed for different deployment targets.

## Production Checklist

- [ ] Generate Gmail app password
- [ ] Update all SMTP environment variables
- [ ] Set strong ADMIN_PASSWORD
- [ ] Generate random SESSION_SECRET
- [ ] Test booking email flow
- [ ] Test contact form email
- [ ] Verify admin dashboard access
- [ ] Check email_logs table is populated
- [ ] Test resend functionality
- [ ] Monitor for failed emails in dashboard

## Support

For issues or questions:
1. Check email_logs table for error details
2. Review browser console for client errors
3. Check server logs for runtime errors
4. Verify environment variables are set correctly
