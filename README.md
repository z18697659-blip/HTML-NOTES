# R.Code By Riah - Paid Access System

## Overview
This system implements a payment-gated access to HTML tutorial notes. Users must:
1. Pay KSh 50 via M-Pesa to **0708443059**
2. Paste the M-Pesa confirmation message
3. Get a unique one-time access password
4. Access the full HTML tutorial

---

## Files Included

### Core Files
- **`index.html`** - Main HTML tutorial (requires authentication)
- **`style.css`** - Styling for the tutorial and responsive design
- **`payment-gate.html`** - Payment verification page (entry point)
- **`payment-style.css`** - Styling for payment gate
- **`README.md`** - This file

---

## How It Works

### User Flow
1. User opens `index.html` directly or visits your website
2. Authentication check runs automatically
3. If no valid session → Redirects to `payment-gate.html`
4. User follows payment instructions:
   - Dials `*150#` on their phone
   - Selects "Send Money"
   - Enters `0708443059`
   - Enters `50` shillings
   - Receives M-Pesa confirmation message
5. User pastes the confirmation message on the payment gate
6. System validates and generates a unique password
7. User gets access to full tutorial content
8. Session is stored in browser's sessionStorage

### Session Management
- **SessionStorage**: Access password stored in browser memory
- **Duration**: Until browser session ends or user logs out
- **Logout button**: Top right of tutorial page
- **Security**: Data cleared when session ends or user logs out

---

## Technical Details

### Authentication Mechanism
- **On payment-gate.html**:
  - User email + M-Pesa message + timestamp → unique password generated
  - Password format: `RCODE-XXXXXXXXXXXX` (16 characters)
  - Stored in `sessionStorage.accessPassword`

- **On index.html**:
  - On page load, checks for valid `sessionStorage.accessPassword`
  - If missing → Redirects to `payment-gate.html`
  - If present → Shows content and enables logout

### M-Pesa Validation
- Checks for keywords: "CONFIRMED", "M-PESA", "REQUEST", "SENT", etc.
- Minimum message length: 10 characters
- Accepts various M-Pesa confirmation formats

### Responsive Design
- Mobile-friendly payment gate
- Responsive tutorial layout
- Works on all devices (phones, tablets, desktops)

---

## Customization Guide

### Change Payment Amount
Edit `payment-gate.html` line ~40:
```html
<span class="amount">50</span>  <!-- Change this to desired amount -->
```

### Change Phone Number
Edit `payment-gate.html` multiple locations:
- Line ~40: Display price
- Line ~52: Phone number display
- Line ~62: In instructions (marked as **0708443059**)

### Customize Welcome Message
Edit `payment-gate.html` line ~35:
```html
<h2>📝 Unlock Full Access</h2>
<p>Complete HTML tutorial and notes - One-time payment</p>
```

### Modify Color Scheme (Payment Page)
Edit `payment-style.css` lines 3-10:
```css
:root {
  --primary-color: #2563eb;      /* Main blue */
  --success-color: #10b981;      /* Green for success */
  --error-color: #ef4444;        /* Red for errors */
  /* ... other colors ... */
}
```

### Modify Color Scheme (Tutorial Page)
Edit `style.css` lines 1-8:
```css
:root {
  --primary-color: #2563eb;      /* Main blue */
  --secondary-color: #64748b;    /* Gray */
  /* ... other colors ... */
}
```

---

## Testing the System

### Test Payments
1. Open `payment-gate.html` in your browser
2. Test with sample M-Pesa message like:
   ```
   CONFIRMED. You have sent KSh50.00 to 0708443059 
   on 23/3/2026 at 10:30 PM. New M-Pesa balance is KSh450.00
   ```
3. Enter any email (e.g., test@example.com)
4. Check the box
5. Click "Verify Payment"
6. You should get an access password
7. Click "Access Notes Now" to go to tutorial

### Test Authentication
1. Open `index.html` directly → Should redirect to payment gate
2. Complete payment flow → Should show tutorial
3. Click "Logout" → Should redirect to payment gate again

---

## Browser Compatibility
- ✓ Chrome/Chromium (latest)
- ✓ Firefox (latest)
- ✓ Safari (latest)
- ✓ Edge (latest)
- ✓ Mobile browsers

---

## Security Notes
- No sensitive data is stored on server (this is client-side validation)
- M-Pesa messages are validated client-side
- Password is generated locally in the browser
- SessionStorage clears when browser closes
- For production: Add server-side validation and database

---

## Deployment Instructions

### Option 1: Simple Web Hosting
1. Upload all files to your web host:
   - `index.html`
   - `style.css`
   - `payment-gate.html`
   - `payment-style.css`
2. Set `index.html` or `payment-gate.html` as entry point

### Option 2: Local Testing
1. Open `payment-gate.html` in your browser
2. Complete payment workflow
3. Access tutorial

### Option 3: GitHub Pages / Netlify
1. Create repository with these files
2. Deploy to GitHub Pages or Netlify
3. Share the URL

---

## Important Reminders

⚠️ **For Production/Real Use**:
- This system is client-side validation only
- For real payment security, integrate with actual M-Pesa API
- Store payment records in database
- Implement server-side verification
- Use SSL/HTTPS in production
- Add rate limiting
- Implement proper password reset mechanism

---

## Troubleshooting

### "Can't access tutorial even with password"
- Clear browser cache and cookies
- Restart browser
- Check if session expired
- Try payment flow again

### "Payment message not validating"
- Paste exact M-Pesa message from phone
- Message must start with "CONFIRMED" or similar
- Check message length (must be > 10 characters)
- Test message: `CONFIRMED. You have sent KSh50.00 to 0708443059`

### "Can't see logout button"
- Refresh the page
- Check if JavaScript is enabled
- Try in a different browser

---

## Contact & Support
For setup help or questions about customization, ensure:
1. All files are in same directory
2. File names are exact (case-sensitive on Linux)
3. JavaScript is enabled in browser
4. Using updated browser version

---

## Version
- **Version**: 1.0
- **Last Updated**: March 23, 2026
- **Status**: Ready for Use

---

**Made with ❤️ for R.Code By Riah**
