# 🚀 School ERP Deployment Setup Guide

## Step 1: Set up Supabase Database (5 minutes)

1. **Create Supabase Account**
   - Go to [supabase.com](https://supabase.com)
   - Sign up for free account
   - Click "New Project"

2. **Create Database Project**
   - Choose organization (free one created automatically)
   - Project name: `school-erp`
   - Database password: Create a strong password (save it!)
   - Region: Choose nearest to your users

3. **Get Database URL**
   - Go to Project Settings → Database
   - Find "Connection string" → "URI"
   - Copy the connection string
   - Replace `YOUR_PASSWORD` and `YOUR_PROJECT_REF` in your `.env` file

4. **Run Database Setup** (after deployment)
   ```bash
   npx prisma db push
   npm run db:seed
   ```

## Step 2: Set up Groq API Key (2 minutes)

1. **Create Groq Account**
   - Go to [console.groq.com](https://console.groq.com)
   - Sign up for free account

2. **Generate API Key**
   - Go to API Keys section
   - Click "Create API Key"
   - Copy the key
   - Replace `your-groq-api-key` in your `.env` file

## Step 3: Deploy to GitHub

1. **Create GitHub Repository**
   - Go to [github.com](https://github.com)
   - Click "New repository"
   - Name: `school-erp`
   - Description: `School ERP System with AI Chatbot`
   - Make it Public (easier for deployment)
   - Don't initialize with README

2. **Push to GitHub**
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/school-erp.git
   git branch -M main
   git push -u origin main
   ```

## Step 4: Deploy to Render (5 minutes)

1. **Create Render Account**
   - Go to [render.com](https://render.com)
   - Sign up for free account

2. **Connect Repository**
   - Click "New" → "Web Service"
   - Connect GitHub account
   - Select `school-erp` repository
   - Use existing `render.yaml` configuration

3. **Set Environment Variables**
   - Go to your service → Environment
   - Add these variables:
     ```
     DATABASE_URL=your_supabase_connection_string
     JWT_SECRET=VwEIQoWjrL/KpETBDEJK4BVZjLA7CMtdQUNG9c0lQYQ=
     GROQ_API_KEY=your_groq_api_key
     ```

4. **Deploy**
   - Render will auto-deploy on push
   - Wait for deployment to complete

## Step 5: Deploy to Vercel (5 minutes)

1. **Create Vercel Account**
   - Go to [vercel.com](https://vercel.com)
   - Sign up for free account

2. **Import Project**
   - Click "Add New" → "Project"
   - Import `school-erp` from GitHub
   - Framework: Next.js (auto-detected)

3. **Set Environment Variables**
   - Add same three variables as Render
   - Click "Deploy"

## Step 6: Final Setup

1. **Run Database Migrations**
   - Connect to your deployed app
   - Run: `/api/db-migrate` (if endpoint exists) or use local setup

2. **Test Your Application**
   - Open your deployed URLs
   - Test login with demo credentials:
     - Admin: admin@school.com / admin123
     - Teacher: teacher@school.com / teacher123  
     - Student: student@school.com / student123

## 🎉 You're Done!

Your School ERP system is now live on both platforms:
- **Render**: `https://your-app-name.onrender.com`
- **Vercel**: `https://your-app-name.vercel.app`

## Troubleshooting

### Database Connection Issues
- Verify Supabase connection string format
- Check if password is correct
- Ensure database is active

### Build Errors
- Check environment variables are correctly set
- Verify Node.js version compatibility
- Check build logs for specific errors

### AI Chatbot Not Working
- Verify Groq API key is valid
- Check if API quota is exceeded
- Ensure network connectivity

## Support

If you encounter issues:
1. Check deployment logs
2. Verify environment variables
3. Test database connection
4. Check API key validity

---

**Total Setup Time**: ~20 minutes
**Total Cost**: $0/month (free tiers)
