# Simply Organic Soap - Full Stack Project

A complete e-commerce solution for an organic soap business, featuring product listings, events, and working payment processing simulation.

## Project Structure

```
scop/
├── backend/           # Express.js server and API
│   ├── data/         # JSON data files
│   ├── server.js     # Main server file
│   ├── package.json  # Backend dependencies
│   └── node_modules/ # Backend node modules
├── frontend/         # Static HTML/CSS/JS client
│   ├── images/       # Product and UI images
│   ├── index.html    # Main HTML file
│   ├── index.css     # Styles
│   └── package.json  # Frontend dependencies (optional)
├── package.json      # Root package.json for scripts
└── README.md        # This file
```

## Features

- **Backend (Express.js)**:
  - RESTful API endpoints
  - Payment processing simulation
  - Newsletter subscription management
  - CORS enabled for frontend communication
  
- **Frontend (Static Site)**:
  - Product catalog with organic soap listings
  - Event/market schedule display
  - Newsletter subscription
  - Payment processing interface (JazzCash, EasyPaisa, Cash on Delivery)
  - Testimonials section
  - Responsive design

## Quick Start

1. **Install backend dependencies**:
   ```bash
   npm run setup
   ```

2. **Start the development server**:
   ```bash
   npm run dev
   ```

3. **Open your browser** to `http://localhost:3000`

## Development Commands

```bash
# Install backend dependencies
npm run install-backend

# Start backend development server
npm run backend

# Start backend production server
npm start

# Serve frontend only (for development)
cd frontend && npm run serve
```

## API Endpoints

- `GET /api/health` - Server health check
- `GET /api/products` - Product listings
- `GET /api/events` - Market events
- `GET /api/testimonials` - Customer testimonials
- `GET /api/collections` - Product collections
- `GET /api/payment-methods` - Available payment methods
- `POST /api/payment/process` - Process payments
- `POST /api/payment/verify` - Verify transactions
- `POST /api/subscribe` - Newsletter subscription

## Technologies

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **CORS** - Cross-origin resource sharing
- **Morgan** - HTTP request logger
- **UUID** - Unique identifier generation

### Frontend
- **HTML5** - Structure
- **CSS3** - Styling and responsive design
- **Vanilla JavaScript** - Client-side functionality
- **Fetch API** - HTTP requests

### Data Storage
- **JSON files** - Simple file-based storage for demo purposes

## Payment Integration

The application includes a payment simulation system supporting:
- **JazzCash** - Pakistani mobile wallet
- **EasyPaisa** - Pakistani mobile payment service
- **Cash on Delivery** - Traditional payment method

## Prerequisites
- Node.js 18+

## Deployment

1. **Backend**: Deploy the `backend/` folder to any Node.js hosting service
2. **Frontend**: Can be served by the backend or deployed separately to any static hosting service
3. **Environment**: Set `NODE_ENV=production` for production builds

## Development Notes

- Data is stored in `backend/data/*.json` files
- Static frontend files are served from the `frontend/` directory
- This is a demo project; no authentication or database is included
- CORS is enabled for cross-origin requests during development