# Deployment Guide 🚀

This guide will walk you through deploying the Mini Team Chat Application to production.

## Prerequisites

- MongoDB Atlas account (free tier available)
- Render account (for backend hosting)
- Vercel account (for frontend hosting)
- Git repository with your code

## Step 1: MongoDB Atlas Setup

### 1.1 Create a Cluster

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Sign up or log in
3. Click "Build a Database"
4. Choose the **FREE** M0 tier
5. Select a cloud provider and region (choose one close to your users)
6. Click "Create Cluster"

### 1.2 Create Database User

1. Go to "Database Access" in the left sidebar
2. Click "Add New Database User"
3. Choose "Password" authentication
4. Enter a username and generate a secure password
5. Set user privileges to "Read and write to any database"
6. Click "Add User"

### 1.3 Configure Network Access

1. Go to "Network Access" in the left sidebar
2. Click "Add IP Address"
3. Click "Allow Access from Anywhere" (0.0.0.0/0)
   - Note: For production, restrict to your server IPs
4. Click "Confirm"

### 1.4 Get Connection String

1. Go to "Database" in the left sidebar
2. Click "Connect" on your cluster
3. Choose "Connect your application"
4. Copy the connection string
5. Replace `<password>` with your database user password
6. Replace `<dbname>` with `team-chat`

Example:
\`\`\`
mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/team-chat?retryWrites=true&w=majority
\`\`\`

## Step 2: Backend Deployment on Render

### 2.1 Prepare Backend

1. Ensure your backend has a \`package.json\` with:
   \`\`\`json
   {
     "scripts": {
       "start": "node dist/index.js",
       "build": "tsc"
     }
   }
   \`\`\`

2. Create a \`render.yaml\` in the backend directory (optional):
   \`\`\`yaml
   services:
     - type: web
       name: team-chat-backend
       env: node
       buildCommand: npm install && npm run build
       startCommand: npm start
   \`\`\`

### 2.2 Deploy to Render

1. Go to [Render Dashboard](https://dashboard.render.com/)
2. Click "New +" → "Web Service"
3. Connect your GitHub repository
4. Configure the service:
   - **Name**: team-chat-backend
   - **Root Directory**: backend
   - **Environment**: Node
   - **Build Command**: \`npm install && npm run build\`
   - **Start Command**: \`npm start\`
   - **Instance Type**: Free

5. Add Environment Variables:
   - \`MONGODB_URI\`: Your MongoDB Atlas connection string
   - \`JWT_SECRET\`: A random secure string (generate with: \`openssl rand -base64 32\`)
   - \`JWT_REFRESH_SECRET\`: Another random secure string
   - \`PORT\`: 5000
   - \`NODE_ENV\`: production
   - \`FRONTEND_URL\`: (will add after frontend deployment)

6. Click "Create Web Service"

7. Wait for deployment to complete (5-10 minutes)

8. Copy your backend URL (e.g., \`https://team-chat-backend.onrender.com\`)

## Step 3: Frontend Deployment on Vercel

### 3.1 Prepare Frontend

1. Ensure your frontend \`package.json\` has:
   \`\`\`json
   {
     "scripts": {
       "build": "next build",
       "start": "next start"
     }
   }
   \`\`\`

### 3.2 Deploy to Vercel

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click "Add New..." → "Project"
3. Import your Git repository
4. Configure the project:
   - **Framework Preset**: Next.js
   - **Root Directory**: frontend
   - **Build Command**: \`npm run build\`
   - **Output Directory**: \`.next\`

5. Add Environment Variables:
   - \`NEXT_PUBLIC_API_URL\`: Your Render backend URL
   - \`NEXT_PUBLIC_WS_URL\`: Your Render backend URL (same as above)

6. Click "Deploy"

7. Wait for deployment (2-5 minutes)

8. Copy your frontend URL (e.g., \`https://team-chat.vercel.app\`)

### 3.3 Update Backend CORS

1. Go back to Render dashboard
2. Open your backend service
3. Go to "Environment"
4. Update \`FRONTEND_URL\` to your Vercel URL
5. Save changes (will trigger redeployment)

## Step 4: Verify Deployment

### 4.1 Test Backend

1. Visit \`https://your-backend.onrender.com/health\`
2. You should see: \`{"status":"ok","timestamp":"..."}\`

### 4.2 Test Frontend

1. Visit your Vercel URL
2. Sign up for a new account
3. Create a channel
4. Send messages
5. Open in another browser/incognito to test real-time features

### 4.3 Test Real-Time Features

1. Open the app in two different browsers
2. Login with different accounts
3. Join the same channel
4. Send messages and verify they appear instantly
5. Check typing indicators
6. Verify online status updates

## Step 5: Custom Domain (Optional)

### For Frontend (Vercel)

1. Go to your project settings in Vercel
2. Click "Domains"
3. Add your custom domain
4. Follow DNS configuration instructions

### For Backend (Render)

1. Go to your service settings in Render
2. Click "Custom Domains"
3. Add your custom domain
4. Update DNS records as instructed
5. Update \`NEXT_PUBLIC_API_URL\` in Vercel

## Troubleshooting

### Backend Issues

**Problem**: Server not starting
- Check Render logs for errors
- Verify all environment variables are set
- Ensure MongoDB connection string is correct

**Problem**: CORS errors
- Verify \`FRONTEND_URL\` matches your Vercel URL exactly
- Check for trailing slashes

### Frontend Issues

**Problem**: Can't connect to backend
- Verify \`NEXT_PUBLIC_API_URL\` is correct
- Check if backend is running (visit /health endpoint)
- Check browser console for errors

**Problem**: WebSocket not connecting
- Ensure \`NEXT_PUBLIC_WS_URL\` is set correctly
- Check if Render allows WebSocket connections (it does)
- Verify JWT token is being sent

### Database Issues

**Problem**: Connection timeout
- Check MongoDB Atlas network access settings
- Verify connection string is correct
- Ensure database user has correct permissions

## Performance Optimization

### Backend
- Enable compression middleware
- Add rate limiting
- Implement caching for frequently accessed data
- Use MongoDB indexes

### Frontend
- Enable Next.js image optimization
- Implement lazy loading for components
- Use React.memo for expensive components
- Optimize bundle size

## Security Checklist

- [ ] Use strong JWT secrets
- [ ] Enable HTTPS only
- [ ] Implement rate limiting
- [ ] Validate all user inputs
- [ ] Sanitize message content
- [ ] Use environment variables for secrets
- [ ] Restrict MongoDB network access
- [ ] Enable CORS only for your domain
- [ ] Implement proper error handling
- [ ] Add request logging

## Monitoring

### Render
- Check service logs regularly
- Set up alerts for downtime
- Monitor resource usage

### Vercel
- Check deployment logs
- Monitor function execution times
- Review analytics

### MongoDB Atlas
- Monitor database performance
- Set up alerts for high usage
- Review slow queries

## Scaling Considerations

### When to Scale

- More than 100 concurrent users
- Message latency increases
- Database queries slow down
- Server CPU/memory maxed out

### How to Scale

1. **Upgrade Render instance** - Move from free to paid tier
2. **Add Redis** - Cache frequently accessed data
3. **Implement CDN** - Use Vercel's edge network
4. **Database optimization** - Add indexes, use aggregation
5. **Load balancing** - Deploy multiple backend instances

## Backup Strategy

### Database Backups
- MongoDB Atlas provides automatic backups on paid tiers
- For free tier, export data periodically using \`mongodump\`

### Code Backups
- Use Git for version control
- Push to GitHub/GitLab regularly
- Tag releases

## Cost Estimate

### Free Tier (Recommended for Testing)
- **MongoDB Atlas**: Free (M0 cluster, 512MB storage)
- **Render**: Free (750 hours/month, sleeps after inactivity)
- **Vercel**: Free (100GB bandwidth, unlimited deployments)
- **Total**: $0/month

### Production Tier (For Real Usage)
- **MongoDB Atlas**: $9/month (M10 cluster, 10GB storage)
- **Render**: $7/month (always-on, 512MB RAM)
- **Vercel**: Free or $20/month (Pro tier for team features)
- **Total**: $16-36/month

## Support

If you encounter issues:
1. Check the logs in Render/Vercel dashboard
2. Review MongoDB Atlas metrics
3. Test locally first to isolate the issue
4. Check environment variables are set correctly

---

**Congratulations! Your Team Chat Application is now live! 🎉**
