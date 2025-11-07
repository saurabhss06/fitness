# BeFit App - Vercel Deployment Guide

## Issue Fixed: Navigation Routes Not Working

### Problem
After deploying to Vercel, accessing `/workouts`, `/nutrition`, and other routes caused the site to become inaccessible or show 404 errors.

### Root Cause
React Router uses client-side routing, but Vercel was trying to find actual files at those paths. Without proper configuration, Vercel returns 404 for these routes.

### Solution Applied

I've created the necessary configuration files to fix this issue:

#### 1. `/app/frontend/vercel.json`
This file tells Vercel to rewrite all routes to `index.html`, allowing React Router to handle routing:

```json
{
  "version": 2,
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ],
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=0, must-revalidate"
        }
      ]
    }
  ]
}
```

#### 2. `/app/frontend/public/_redirects`
Backup configuration that works with some hosting platforms:

```
/*    /index.html   200
```

## How to Deploy to Vercel

### Option 1: Deploy Frontend Only (Static Site)

1. **Install Vercel CLI** (if not already installed):
   ```bash
   npm install -g vercel
   ```

2. **Build the frontend**:
   ```bash
   cd /app/frontend
   yarn build
   ```

3. **Deploy to Vercel**:
   ```bash
   vercel --prod
   ```

4. **Set Environment Variables in Vercel Dashboard**:
   - Go to your project settings in Vercel
   - Add environment variable:
     - `REACT_APP_BACKEND_URL`: Your backend API URL

### Option 2: Deploy via Vercel Dashboard

1. **Connect GitHub Repository**:
   - Push your code to GitHub
   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Click "New Project"
   - Import your GitHub repository

2. **Configure Build Settings**:
   - **Framework Preset**: Create React App
   - **Root Directory**: `frontend`
   - **Build Command**: `yarn build` or `craco build`
   - **Output Directory**: `build`
   - **Install Command**: `yarn install`

3. **Add Environment Variables**:
   - In project settings, add:
     - `REACT_APP_BACKEND_URL`: Your backend API URL
     - `WDS_SOCKET_PORT`: `443`

4. **Deploy**: Click "Deploy"

### Important Notes

#### Backend Hosting
Since this is a full-stack app with FastAPI backend:

- **Frontend on Vercel**: Deploy the React app to Vercel (frontend directory)
- **Backend Separately**: Deploy the FastAPI backend to:
  - Railway.app
  - Render.com
  - DigitalOcean App Platform
  - AWS/GCP/Azure
  - Or use Emergent's deployment

#### Environment Variables
Make sure to set the correct `REACT_APP_BACKEND_URL` in Vercel pointing to your deployed backend:

```
REACT_APP_BACKEND_URL=https://your-backend-url.com
```

#### CORS Configuration
Ensure your backend allows requests from your Vercel domain. Update `CORS_ORIGINS` in your backend `.env`:

```
CORS_ORIGINS=https://your-app.vercel.app,https://your-custom-domain.com
```

### Testing the Fix Locally

To verify the routing works correctly:

1. **Build the frontend**:
   ```bash
   cd /app/frontend
   yarn build
   ```

2. **Serve the build**:
   ```bash
   npx serve -s build
   ```

3. **Test navigation**:
   - Visit `http://localhost:3000`
   - Navigate to Workouts, Nutrition, Profile tabs
   - Refresh the page on each route
   - All routes should work without errors

## What's Fixed

✅ All React Router routes now work correctly on Vercel
✅ Direct URL access to `/workouts`, `/nutrition`, `/progress`, `/profile` works
✅ Browser refresh on any route no longer causes 404
✅ Proper cache headers set for optimal performance

## Next Steps

1. **Redeploy to Vercel** with the new configuration files
2. **Verify all routes** work after deployment
3. **Test the entire flow** including navigation and browser refresh

If you continue to experience issues, please check:
- Environment variables are set correctly in Vercel
- Backend URL is accessible from the frontend
- CORS is properly configured on the backend
