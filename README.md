# 🍩 King Glazer Profit Calculator

A comprehensive profit calculator for the $DONUT King Glazer mining mechanism on Base blockchain.

## Features

- 💰 Calculate profit/loss for all 60 minutes of Dutch auction
- 🔄 Toggle between USD and ETH input
- 📊 Real-time ETH price from CoinGecko API
- 📈 Detailed 60-minute analysis table
- 🎯 Break-even minute calculation
- 📱 Fully responsive design

## How It Works

1. Enter your purchase amount in USD or ETH
2. Adjust DONUT price and emission rate if needed
3. Click "Calculate" to see full 60-minute profit analysis
4. View break-even minute and best/worst case scenarios

## Deployment Instructions

### Deploy to Vercel (Recommended)

#### Option 1: Using Vercel CLI

1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Navigate to project directory:
```bash
cd donut-calculator
```

3. Deploy:
```bash
vercel
```

4. Follow the prompts:
   - Set up and deploy? **Y**
   - Which scope? Select your account
   - Link to existing project? **N**
   - Project name? Press Enter (use default) or enter custom name
   - In which directory is your code located? **./**, press Enter
   - Want to override settings? **N**

5. Your site will be deployed! You'll get a URL like:
   - `https://donut-king-glazer-calculator.vercel.app`

#### Option 2: Using Vercel Dashboard

1. Go to [vercel.com](https://vercel.com)
2. Click "Add New" → "Project"
3. Import from Git or upload this folder
4. Vercel will auto-detect settings
5. Click "Deploy"

#### Option 3: Using GitHub

1. Create a new GitHub repository
2. Push this code to the repository:
```bash
git init
git add .
git commit -m "Initial commit: King Glazer Calculator"
git branch -M main
git remote add origin YOUR_GITHUB_REPO_URL
git push -u origin main
```

3. Go to [vercel.com](https://vercel.com)
4. Click "Add New" → "Project"
5. Import your GitHub repository
6. Click "Deploy"

### Deploy to Netlify

1. Go to [netlify.com](https://netlify.com)
2. Drag and drop the `donut-calculator` folder
3. Your site will be live instantly!

### Deploy to GitHub Pages

1. Create a GitHub repository
2. Go to repository Settings → Pages
3. Select branch and folder
4. Your site will be available at `https://yourusername.github.io/repo-name`

## Project Structure

```
donut-calculator/
├── index.html          # Main application file
├── vercel.json        # Vercel configuration
├── package.json       # Project metadata
└── README.md          # This file
```

## Technical Details

- **Framework**: Pure HTML/CSS/JavaScript (no dependencies)
- **API**: CoinGecko API for ETH price
- **Styling**: Custom CSS with gradients and animations
- **Responsive**: Mobile-first design

## Configuration

The calculator uses these default values:
- ETH Price: Auto-fetched from CoinGecko API
- DONUT Price: $0.04719
- Emission Rate: 4 DONUT/second
- Formula: New Epoch Init Price = Your Purchase × 2

## License

MIT License - Feel free to use and modify!

## Author

Created by DuySkye for the $DONUT community on Base blockchain.
