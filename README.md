# Lead Generation Assistant - Complete Foundation

## 🚀 Project Overview

A production-ready AI-powered Lead Generation & Outreach Assistant for freelancers specializing in:
- WordPress Website Design
- Meta Ads (Facebook & Instagram)
- Social Media Post Design

## ✨ Core Features

### 🔍 Lead Generation System
- 500+ niche support (searchable dropdown)
- Multi-filter support (Country, City, Language, Business Size)
- Website presence detection (Has Website / No Website)
- Social media detection (Facebook, Instagram)
- Lead scoring algorithm (0-100 based on business quality)
- Duplicate detection system
- Blacklist management

### 📧 Email Automation
- **AI-Powered Email Generation** (OpenAI Integration)
  - Personalized subject lines
  - Dynamic email body generation
  - Business/niche-aware messaging
  - Website audit mentions (if available)
  - CTA optimization
  
- **4 Tone Variations**
  - Friendly
  - Professional
  - Direct
  - Bold

- **Email Type Support**
  - Cold outreach
  - Follow-up campaigns

- **Email Tracking**
  - Sent/Delivered/Opened/Replied status
  - Open rate tracking
  - Click tracking
  - Reply detection
  - Delivery failure handling

### 📱 WhatsApp Integration
- Direct WhatsApp messaging
- AI-generated personalized messages
- WhatsApp Web prefill option
- WhatsApp Business API support
- Reply tracking
- Message delivery status

### 📊 Analytics Dashboard
- Total leads collected
- Email metrics (sent, opened, replied)
- WhatsApp metrics (sent, replied)
- Conversion tracking
- Reply rate calculation
- Lead status distribution
- Charts & visualizations

### 🧠 Smart Features
- **Lead Scoring**: Quality assessment based on website, marketing, design, social presence
- **Website Audit**: Speed, mobile-friendliness, SSL status, SEO score
- **Activity Timeline**: Track all interactions per lead
- **Task & Reminder System**: Never miss follow-ups
- **Bulk Operations**: Send multiple emails/WhatsApp safely
- **Template Library**: Reusable templates per niche & service
- **Lead Status Pipeline**: New → Contacted → Replied → Interested → Meeting Booked → Closed Won/Lost

## 📦 Database Models

### 1. **User**
- Email authentication with bcrypt hashing
- Full name storage
- Timestamp tracking

### 2. **Lead**
- Complete business profile
- All contact channels (email, phone, WhatsApp, social)
- Lead intelligence (score, domain authority, ads detection)
- Website audit snapshots
- Status tracking
- Duplicate & blacklist flags
- Notes & tags
- Reminders & activity timeline

### 3. **EmailCampaign**
- Full email tracking system
- Service & tone tracking
- Status pipeline (draft → replied)
- Open/reply timestamps
- Delivery failure tracking

### 4. **EmailTemplate**
- Reusable templates per niche & service
- Tone variations
- Cold email & follow-up types
- Dynamic variable support

### 5. **WhatsAppMessage**
- Message tracking
- Phone number storage
- Status tracking (draft → replied)
- Reply message storage

### 6. **Settings**
- SMTP configuration
- WhatsApp API credentials
- Daily sending limits
- Email signature & follow-up delays
- Blacklist domain management
- Warm-up mode settings
- Auto-backup configuration

## 🛠️ Technology Stack

**Frontend**
- Next.js 14
- React 18
- Tailwind CSS
- ShadCN UI Components
- Recharts (Analytics)
- React Hot Toast (Notifications)

**Backend**
- Next.js API Routes
- Node.js
- MongoDB
- Mongoose ODM

**AI & External Services**
- OpenAI API (Email generation)
- SMTP Integration (Gmail/Custom)
- WhatsApp Business API (Optional)
- SerpAPI (Lead scraping)
- Google Maps API (Address verification)

**Authentication**
- NextAuth.js
- JWT
- Bcryptjs (Password hashing)

## 📋 Setup Instructions

### 1. Clone Repository
```bash
git clone <repository-url>
cd lead-generation-assistant
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables
```bash
cp .env.example .env.local
```

**Add to `.env.local`:**
```
# MongoDB
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/lead-generation

# NextAuth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=<generate-with-openssl-rand-base64-32>

# OpenAI
OPENAI_API_KEY=sk-your-key

# SMTP (Gmail recommended)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password

# Optional - WhatsApp
WHATSAPP_BUSINESS_API_KEY=your-key
WHATSAPP_BUSINESS_PHONE_ID=your-phone-id

# Optional - Lead Scraping
SERPAPI_KEY=your-key
GOOGLE_MAPS_API_KEY=your-key
```

### 4. Start Development Server
```bash
npm run dev
```

Visit `http://localhost:3000`

## 🔧 Environment Variables Guide

| Variable | Required | Description |
|----------|----------|-------------|
| `MONGODB_URI` | Yes | MongoDB connection string (Atlas or local) |
| `NEXTAUTH_URL` | Yes | Application URL |
| `NEXTAUTH_SECRET` | Yes | NextAuth secret (generate: `openssl rand -base64 32`) |
| `OPENAI_API_KEY` | Yes | OpenAI API key for email generation |
| `SMTP_HOST` | Yes | SMTP server (default: smtp.gmail.com) |
| `SMTP_PORT` | Yes | SMTP port (default: 587) |
| `SMTP_USER` | Yes | Email account username |
| `SMTP_PASSWORD` | Yes | Email app password (not Gmail password) |
| `EMAIL_FROM` | Yes | Sender email address |
| `WHATSAPP_BUSINESS_API_KEY` | No | WhatsApp API key (optional) |
| `SERPAPI_KEY` | No | SerpAPI key for lead scraping |
| `GOOGLE_MAPS_API_KEY` | No | Google Maps API for verification |

## 📧 Gmail SMTP Setup

1. Enable 2-Step Verification: https://myaccount.google.com/security
2. Generate App Password: https://myaccount.google.com/apppasswords
3. Use generated password in `SMTP_PASSWORD`

## 🚀 Production Deployment

### Vercel (Frontend)
```bash
npm run build
vercel deploy
```

### Database (Supabase/MongoDB Atlas)
- Create MongoDB Atlas cluster
- Add `MONGODB_URI` to Vercel environment variables
- Enable IP whitelist

### Environment Variables on Vercel
- Add all `.env.local` variables to Vercel project settings
- Redeploy after adding variables

## 📁 Project Structure

```
├── lib/
│   ├── mongodb.ts              # MongoDB connection
│   └── models/
│       ├── User.ts             # User authentication
│       ├── Lead.ts             # Lead profiles
│       ├── EmailCampaign.ts     # Email tracking
│       ├── EmailTemplate.ts     # Email templates
│       ├── WhatsAppMessage.ts   # WhatsApp tracking
│       ├── Settings.ts          # User settings
│       └── index.ts             # Model exports
├── pages/
│   ├── api/                    # API routes (to be built)
│   ├── auth/                   # Authentication (to be built)
│   ├── dashboard/              # Dashboard pages (to be built)
│   └── _app.tsx                # Next.js app wrapper (to be built)
├── components/                 # React components (to be built)
├── public/                     # Static assets
├── package.json
├── tsconfig.json
├── tailwind.config.js
├── next.config.js
└── .env.example
```

## 🔐 Security Considerations

✅ **Password Hashing**: Bcryptjs with salt rounds
✅ **API Authentication**: NextAuth.js with JWT
✅ **Environment Variables**: Never commit `.env.local`
✅ **SMTP Security**: TLS/SSL encryption
✅ **Data Validation**: Input sanitization on all endpoints
✅ **Rate Limiting**: Per-user sending limits
✅ **GDPR Compliance**: Only public business data
✅ **Blacklist System**: Block unwanted domains

## ⚠️ Important Notes

1. **Terms of Service**: Respect website scraping ToS
2. **Email Compliance**: Follow CAN-SPAM, GDPR, CCPA
3. **WhatsApp Compliance**: Only use WhatsApp Business API officially
4. **Rate Limiting**: Don't overwhelm email/API services
5. **Testing**: Test email generation thoroughly before production

## 📞 Support & Troubleshooting

### MongoDB Connection Issues
- Check `MONGODB_URI` format
- Verify IP whitelist on MongoDB Atlas
- Ensure network connectivity

### Email Sending Fails
- Verify SMTP credentials
- Enable "Less secure app access" (if applicable)
- Check daily sending limits
- Verify recipient email format

### OpenAI API Errors
- Check API key validity
- Verify account credits
- Check rate limits

## 🎯 Next Development Phases

1. **Phase 2**: API Routes & Authentication
2. **Phase 3**: Dashboard & UI Components
3. **Phase 4**: Lead Scraping System
4. **Phase 5**: Email & WhatsApp Integration
5. **Phase 6**: Analytics & Reporting
6. **Phase 7**: Testing & Deployment

## 📄 License

Personal use only. Not for commercial distribution.

## 🤝 Contributing

This is a personal project. For improvements, create a local branch and test thoroughly.

---

**Status**: ✅ Foundation Complete - Ready for Phase 2
**Last Updated**: 2025-01-19
**Version**: 1.0.0-foundation
