# NANNOTES Free Deployment Guide

## Complete Free-Tier Deployment Steps

### Step 1: Deploy MongoDB (Free - Atlas)

1. Go to https://www.mongodb.com/cloud/atlas/register
2. Sign up for free account
3. Create a **FREE M0 Cluster**:
   - Choose AWS or any cloud provider
   - Select free tier region (closest to you)
   - Cluster name: `nannotes-cluster`
4. Create Database User:
   - Username: `nannotes_user`
   - Password: (generate strong password - save it!)
5. Network Access:
   - Click "Add IP Address"
   - Select "Allow access from anywhere" (0.0.0.0/0)
6. Get Connection String:
   - Click "Connect" → "Connect your application"
   - Copy connection string
   - Replace `<password>` with your actual password
   - Example: `mongodb+srv://nannotes_user:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/nannotes?retryWrites=true&w=majority`

### Step 2: Deploy Backend to Render (Free)

1. Go to https://render.com and sign up/login with GitHub
2. Click "New +" → "Web Service"
3. Connect GitHub repository: `saikumarreddyappidi/NANNOTES`
4. Configure:
   - **Name**: `nannotes-backend`
   - **Region**: Oregon (US West) or closest to you
   - **Branch**: `main`
   - **Root Directory**: `backend`
   - **Runtime**: Node
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm start`
   - **Instance Type**: **FREE** (important!)

5. Add Environment Variables:
   ```
   NODE_ENV=production
   PORT=10000
   JWT_SECRET=your-super-secret-jwt-key-change-this-to-random-string
   MONGODB_URI=mongodb+srv://nannotes_user:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/nannotes
   ```

6. Click "Create Web Service"
7. Wait 5-10 minutes for deployment
8. Copy your backend URL: `https://nannotes-backend.onrender.com`

### Step 3: Update Frontend Configuration

Update the frontend to use your deployed backend URL.

### Step 4: Redeploy Frontend

After updating the backend URL, redeploy to GitHub Pages.

## Important Notes

- **Render Free Tier**: Spins down after 15 minutes of inactivity, first request may take 30-60 seconds
- **MongoDB Atlas**: 512 MB storage free forever
- **GitHub Pages**: Unlimited static hosting for public repos

## Testing Your Deployment

1. Visit: https://saikumarreddyappidi.github.io/NANNOTES
2. Try to register/login
3. If errors occur, check Render logs

## Optional: File Upload (AWS S3)

For file uploads to work, you need AWS S3:
- Sign up for AWS Free Tier
- Create S3 bucket
- Add credentials to Render environment variables:
  - AWS_ACCESS_KEY_ID
  - AWS_SECRET_ACCESS_KEY
  - AWS_S3_BUCKET
  - AWS_REGION

Without S3, file upload features won't work but the rest of the app will function.
