# NANNOTES Deployment Guide

## Prerequisites
- GitHub account with repository: https://github.com/saikumarreddyappidi/NANNOTES.git
- MongoDB Atlas account (for production database)
- Railway/Vercel/Render account

## Option 1: Railway Deployment (Recommended)

### Step 1: Setup MongoDB Atlas
1. Go to https://www.mongodb.com/cloud/atlas
2. Create a free cluster
3. Create a database user with password
4. Get your connection string (replace `<password>` with actual password)

### Step 2: Deploy to Railway
```bash
# Login to Railway
railway login

# Initialize project
railway init

# Add MongoDB plugin (or use external MongoDB Atlas)
railway add

# Set environment variables
railway variables set MONGODB_URI="your-mongodb-connection-string"
railway variables set JWT_SECRET="your-secret-key-here"
railway variables set PORT=5000
railway variables set NODE_ENV="production"
railway variables set AWS_ACCESS_KEY_ID="your-aws-key"
railway variables set AWS_SECRET_ACCESS_KEY="your-aws-secret"
railway variables set AWS_REGION="us-east-1"
railway variables set AWS_S3_BUCKET="your-bucket-name"

# Deploy
railway up
```

### Step 3: Deploy Frontend Separately
You can deploy the frontend to:
- **Vercel**: Connect your GitHub repo, set build directory to `frontend`
- **Netlify**: Similar process
- **Railway**: Deploy as separate service

## Option 2: Vercel Deployment (Frontend + Serverless Backend)

### Backend Setup
```bash
cd backend
npm run build
```

### Frontend Setup
```bash
cd frontend
# Update API endpoint in .env
echo "REACT_APP_API_URL=https://your-backend-url.vercel.app" > .env.production
npm run build
```

### Deploy to Vercel
```bash
npm install -g vercel
vercel login
vercel --prod
```

Add environment variables in Vercel dashboard:
- MONGODB_URI
- JWT_SECRET
- AWS credentials
- NODE_ENV=production

## Option 3: Render Deployment

### Create render.yaml
```yaml
services:
  - type: web
    name: nannotes-backend
    env: node
    buildCommand: cd backend && npm install && npm run build
    startCommand: cd backend && npm start
    envVars:
      - key: MONGODB_URI
        sync: false
      - key: JWT_SECRET
        sync: false
      - key: NODE_ENV
        value: production

  - type: web
    name: nannotes-frontend
    env: static
    buildCommand: cd frontend && npm install && npm run build
    staticPublishPath: ./frontend/build
    envVars:
      - key: REACT_APP_API_URL
        sync: false
```

## Required Environment Variables

### Backend (.env)
```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/nannotes
JWT_SECRET=your-super-secret-jwt-key-change-this
PORT=5000
NODE_ENV=production
AWS_ACCESS_KEY_ID=your-aws-access-key
AWS_SECRET_ACCESS_KEY=your-aws-secret-key
AWS_REGION=us-east-1
AWS_S3_BUCKET=nannotes-uploads
CORS_ORIGIN=https://your-frontend-url.com
```

### Frontend (.env.production)
```
REACT_APP_API_URL=https://your-backend-url.com
```

## Post-Deployment Checklist
- [ ] MongoDB connection is working
- [ ] Environment variables are set correctly
- [ ] CORS is configured for your frontend URL
- [ ] File uploads work (S3 configured)
- [ ] JWT authentication works
- [ ] Test user registration and login
- [ ] Test all features (notes, whiteboard, PDF, forum)

## Quick Deploy Commands

### Push to GitHub first
```bash
git add .
git commit -m "Prepare for deployment"
git push origin main
```

### Railway Deploy
```bash
railway login
railway link
railway up
```

### Vercel Deploy
```bash
vercel --prod
```

## Troubleshooting
- Check logs: `railway logs` or Vercel/Render dashboard
- Verify environment variables are set
- Check MongoDB connection string
- Ensure build commands completed successfully
- Verify CORS settings match your frontend URL
