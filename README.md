# E-Commerce Chatbot

An AI-powered e-commerce chatbot that helps customers shop, track orders, and receive personalized product recommendations.

## What is this project?

A conversational AI e-commerce application that allows users to:

- **Chat with AI** to ask about products and orders
- **Track orders** quickly and easily
- **Get personalized product recommendations** based on shopping behavior

## Key Features

### Smart Shopping Assistant
- Chat with AI to find products
- Ask about product details, pricing
- Quick prompts for common questions

### Order Tracking
- Check order status
- View order history
- Receive status updates

### Personalized Recommendations
- Products suggested based on browsing and purchase history
- Easy add-to-cart functionality

## Getting Started

### Prerequisites
- Node.js 18+
- A Supabase account (for database)

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd ecommerce-chatbot

# Install dependencies
npm install

# Create environment file
cp .env.example .env.local
# Fill in your Supabase credentials in .env.local

# Run the app
npm run dev
```

### Supabase Setup

See [SUPABASE_SETUP.md](./SUPABASE_SETUP.md) for:
- Creating the `users` table
- Configuring Authentication
- Setting up Row Level Security (RLS)

### Launch the App

Open [http://localhost:3000](http://localhost:3000)

## Screenshots

```
┌─────────────────────────────────────────────────────────────┐
│  Sidebar          Chat Interface          Recommendations   │
│  ┌─────────┐      ┌──────────────────┐    ┌──────────────┐  │
│  │ Chatbot │      │ AI Chat Messages │    │ Products    │  │
│  │ List    │      │                  │    │             │  │
│  │        │      │                  │    │             │  │
│  │        │      │                  │    │             │  │
│  └─────────┘      └──────────────────┘    └──────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Frontend | Next.js, React |
| Database | Supabase |
| UI | Tailwind CSS, shadcn/ui |
| State | Zustand |
| Deployment | Netlify |

## Contact

For questions, feel free to reach out or create an issue in the repository.
