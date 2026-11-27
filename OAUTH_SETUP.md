# OAuth Login Setup Guide

## Overview
Your NestNet Properties application now supports Google and Facebook OAuth login! Users can sign in with their Google or Facebook accounts to access the platform.

## What's Been Implemented

✅ **Google OAuth Integration**
- Full Google Sign-In flow
- Fetches user email automatically
- Creates account if user doesn't exist
- Works on both desktop and mobile browsers

✅ **Facebook OAuth Integration**  
- Full Facebook Login flow
- Fetches user email automatically
- Creates account if user doesn't exist
- Works on both desktop and mobile browsers

✅ **Backend API Endpoints**
- `/api/auth/google` - Google OAuth login
- `/api/auth/facebook` - Facebook OAuth login

## Setup Instructions

### 1. Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable **Google+ API**:
   - Navigate to "APIs & Services" > "Library"
   - Search for "Google+ API" and enable it
4. Create OAuth credentials:
   - Go to "APIs & Services" > "Credentials"
   - Click "Create Credentials" > "OAuth client ID"
   - Choose "Web application"
   - Add authorized JavaScript origins:
     - `http://localhost:8080`
     - `http://localhost:5173` (Vite dev server)
   - Add authorized redirect URIs:
     - `http://localhost:8080`
   - Copy the **Client ID**

5. Add to environment variables:
Create or update `.env` file in root directory:
```env
VITE_GOOGLE_CLIENT_ID=your-google-client-id-here
```

### 2. Facebook OAuth Setup

1. Go to [Facebook Developers](https://developers.facebook.com/)
2. Create a new app or use existing one
3. Add **Facebook Login** product
4. Configure Facebook Login settings:
   - Valid OAuth Redirect URIs:
     - `http://localhost:8080`
     - `https://localhost:8080`
5. Get your **App ID** from settings
6. Set environment variables:
```env
VITE_FACEBOOK_APP_ID=your-facebook-app-id-here
```

### 3. Update .env File

Create or update `.env` file in project root:

```env
# Google OAuth
VITE_GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com

# Facebook OAuth
VITE_FACEBOOK_APP_ID=your-facebook-app-id

# JWT Secret (existing)
JWT_SECRET=nestnet-secret-key-2024
```

### 4. Restart Development Server

After adding environment variables, restart the dev server:

```bash
npm run dev
```

## How It Works

### User Flow:
1. User clicks "Google" or "Facebook" button on login page
2. OAuth popup opens (works on desktop and mobile)
3. User authenticates with their Google/Facebook account
4. App receives access token
5. Backend verifies token with Google/Facebook API
6. Backend fetches user email and profile
7. User is automatically created if doesn't exist
8. User is logged in and redirected to dashboard

### Security Features:
- ✅ Token verification with Google/Facebook API
- ✅ Email address validation
- ✅ Automatic account creation
- ✅ JWT token generation for session management
- ✅ Secure authentication flow

## Testing OAuth Login

### Testing Locally:

1. **Start the development server:**
   ```bash
   npm run dev
   ```

2. **Navigate to login page:**
   - Go to `http://localhost:8080/login`

3. **Test Google Login:**
   - Click "Google" button
   - Select your Google account
   - Grant permissions
   - Should be logged in automatically

4. **Test Facebook Login:**
   - Click "Facebook" button
   - Login with Facebook credentials
   - Grant permissions
   - Should be logged in automatically

### Testing on Mobile Devices:

1. Find your computer's IP address:
   - Windows: `ipconfig`
   - Mac/Linux: `ifconfig`

2. Access from mobile browser:
   - Use your computer's IP with port 8080
   - Example: `http://192.168.1.100:8080/login`

3. OAuth login will work the same way
   - Popup opens on mobile browser
   - User authenticates
   - Gets redirected back to app

## Troubleshooting

### Issue: "Google/Facebook login failed"
**Solution:** 
- Check environment variables are set correctly
- Verify OAuth credentials in Google Cloud Console / Facebook Developers
- Ensure redirect URIs match exactly

### Issue: "Could not retrieve email"
**Solution:**
- Google: Check if Google+ API is enabled
- Facebook: Ensure `email` permission is requested
- User might need to grant email permission manually

### Issue: OAuth popup blocked
**Solution:**
- Allow popups in browser settings
- Try in incognito/private mode
- Clear browser cache

### Issue: Redirect URI mismatch
**Solution:**
- Check authorized redirect URIs in OAuth settings
- Must match exactly including protocol (http vs https)
- For localhost, use `http://localhost:8080`

## Production Deployment

For production deployment:

1. Update OAuth credentials:
   - Add production domain to authorized origins
   - Add production redirect URIs
   - Update environment variables with production IDs

2. Example production `.env`:
```env
VITE_GOOGLE_CLIENT_ID=your-production-google-client-id
VITE_FACEBOOK_APP_ID=your-production-facebook-app-id
```

3. Deploy with environment variables:
   - Netlify: Add in site settings > Environment variables
   - Vercel: Add in project settings > Environment variables

## Additional Features

The OAuth integration also includes:
- ✅ Automatic user account creation
- ✅ Email-based user identification
- ✅ Profile picture support (Google)
- ✅ Name splitting into first/last name
- ✅ Automatic email verification
- ✅ Mobile-responsive OAuth flow

## Code Files

Key files for OAuth:
- `client/lib/oauth.ts` - OAuth utility functions
- `client/components/auth/Login.tsx` - Login UI with OAuth buttons
- `client/pages/LoginPage.tsx` - OAuth handlers
- `server/routes/auth.ts` - Backend OAuth endpoints
- `server/index.ts` - Route registration

## Support

If you encounter issues:
1. Check browser console for errors
2. Verify OAuth credentials
3. Test in incognito mode
4. Check network tab for API calls
5. Review environment variables

---

**Ready to use!** Your users can now sign in with Google or Facebook with just one click! 🎉




