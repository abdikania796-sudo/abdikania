# 📱 Cafe Stock Manager - React Native App

A comprehensive mobile application for managing cafe inventory in real-time.

## ✨ Features

### 📊 Dashboard
- **Quick Stats**: View total products, in-stock items, and out-of-stock items at a glance
- **Out-of-Stock Alerts**: Get notified immediately when products run out
- **Category Overview**: Browse all 10 product categories with item counts
- **Easy Navigation**: One-tap access to any category

### 📦 Inventory Management
- **Real-time Updates**: Add or remove stock with instant synchronization
- **Search Functionality**: Quickly find products across categories
- **Status Badges**: Visual indicators for in-stock and out-of-stock items
- **Quantity Display**: Clear quantity information for each product

### 🍯 10 Product Categories
1. **Syrups** (11 items) - Vanilla, Caramel, Passion, Mango, Green Apple, Pineapple, Watermelon, Strawberry, Peach, Hazelnut, Mint
2. **Sauces** (7 items) - Strawberry, Mango, Chocolate, Caramel, Passion Fruit, Peach, Blueberry
3. **Frape Powders** (6 items) - Caramel, Dark Chocolate, White Chocolate, Oreo, Cookie, Lotus
4. **Hot Cups** (3 sizes) - 12oz, 16oz, 20oz
5. **Ice Cups** (3 sizes) - 12oz, 16oz, 20oz
6. **Milk** (2 types) - Condensed Milk, Marathi Milk
7. **Sprite** - 750ml
8. **Water** - 500ml
9. **Software** - License management
10. **Coffee Beans** - 1kg bags

### 🔧 Settings & Maintenance
- **Connection Status**: Check API connectivity
- **Data Refresh**: Manually sync inventory from server
- **Export Data**: Export inventory to CSV format
- **Version Information**: App version and copyright details

## 🎨 UI Design

### Color Scheme
- **Primary**: #4ECDC4 (Teal)
- **Success**: #4ECDC4 (Green)
- **Error**: #FF6B6B (Red)
- **Warning**: #FFD93D (Yellow)
- **Background**: #F8F9FA (Light Gray)
- **Header**: #2C3E50 (Dark Blue-Gray)

### Responsive Layout
- Bottom tab navigation for easy switching between views
- Collapsible categories grid
- Full-width product list for easy scrolling
- Touch-optimized buttons and controls

## 🚀 Getting Started

### Prerequisites
- Node.js 14+
- Expo CLI: `npm install -g expo-cli`
- Expo Go app (iOS or Android)

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm start

# For Android
npm run android

# For iOS
npm run ios

# For Web
npm run web
```

### API Connection
Update `API_URL` in `App.js` to match your backend server:
```javascript
const API_URL = 'http://localhost:5000/api';
```

## 📱 Screen Descriptions

### Dashboard Screen
```
┌─────────────────────────────┐
│  🏪 Cafe Stock Manager      │
├─────────────────────────────┤
│  [48] [45] [3]              │
│  Items In Out               │
├─────────────────────────────┤
│  📊 Quick Stats             │
│  [Total] [In Stock] [Out]   │
├─────────────────────────────┤
│  ⚠️ Items Out of Stock      │
│  3 product(s) need restocking
├─────────────────────────────┤
│  Categories Grid            │
│  [🍯Syrups] [🍶Sauces]     │
│  [❄️Frapes] [☕Cups]       │
│  ... more categories ...    │
└─────────────────────────────┘
```

### Inventory Screen
```
┌─────────────────────────────┐
│  ◄ 🍯 Syrups               │
├─────────────────────────────┤
│  🔍 Search products...      │
├─────────────────────────────┤
│  Vanilla Syrup       ✓ In   │
│  Qty: 50    [-]    [+]      │
├─────────────────────────────┤
│  Caramel Syrup       ✗ Out  │
│  Qty: 0     [-]    [+]      │
├─────────────────────────────┤
│  ... more products ...      │
└─────────────────────────────┘
```

### Settings Screen
```
┌─────────────────────────────┐
│  📱 Application Settings    │
├─────────────────────────────┤
│  API Connection    Connected│
│  Database          SQLite3  │
│  Total Categories  10       │
│  Last Sync         Just now │
├─────────────────────────────┤
│  🔧 Maintenance             │
│  [⟳ Refresh Data]           │
│  [⬇ Export Inventory]       │
├─────────────────────────────┤
│  Cafe Stock v1.0.0          │
│  © 2026 Your Cafe           │
└─────────────────────────────┘
```

## 🛠️ API Integration

The app connects to a Node.js/Express backend that manages:

### Endpoints Used
- `GET /api/{category}` - Fetch all products in category
- `GET /api/{category}/{id}` - Fetch single product
- `PUT /api/{category}/{id}` - Update product quantity
- `POST /api/{category}` - Add new product
- `DELETE /api/{category}/{id}` - Remove product

### Data Format
```json
{
  "id": 1,
  "name": "Vanilla Syrup",
  "quantity": 50,
  "status": "in_stock",
  "created_at": "2026-04-26T10:00:00Z",
  "updated_at": "2026-04-26T10:00:00Z"
}
```

## 📊 Key Functions

### `fetchAllProducts()`
- Fetches inventory from all 10 categories
- Updates local state
- Handles errors gracefully

### `getStockStats()`
- Calculates total, in-stock, and out-of-stock items
- Used for dashboard statistics
- Real-time updates

### `handleUpdateStock()`
- Updates quantity for a specific product
- Syncs with backend
- Shows success/error feedback

## 🎯 Features in Detail

### Smart Alerts
- Automatic out-of-stock detection
- Count of items needing restock
- Visual warning boxes

### Search Functionality
- Real-time search across category
- Case-insensitive matching
- Instant filtering

### Quantity Management
- Increment/decrement buttons
- Prevents negative quantities
- Immediate API updates

### Visual Feedback
- Loading indicators
- Success notifications
- Error alerts
- Color-coded status badges

## 🔐 Data Security
- Direct API communication
- Real-time database sync
- Error handling for network issues
- Validation before submission

## 📈 Performance
- Efficient FlatList rendering
- Lazy loading for categories
- Optimized re-renders
- Minimal API calls

## 🐛 Troubleshooting

### App won't connect to API
1. Check if backend server is running on port 5000
2. Update `API_URL` to match your server IP
3. Ensure phone/emulator can reach backend

### Products not loading
1. Verify backend is running: `npm start` (in backend folder)
2. Check network connectivity
3. Try refreshing from Settings tab

### Updates not syncing
1. Check API endpoint is correct
2. Ensure backend database has tables created
3. Try closing and reopening app

## 📚 File Structure

```
cafe-stock-manager/
├── App.js              # Main app component
├── index.js            # Entry point
├── package.json        # Dependencies
└── assets/             # Images and icons
```

## 🚀 Future Enhancements
- [ ] Barcode scanning for quick updates
- [ ] Photo upload for product verification
- [ ] Advanced reporting and analytics
- [ ] Offline mode with sync
- [ ] Multi-location support
- [ ] User authentication
- [ ] Push notifications
- [ ] Historical data charts

## 📞 Support

For issues or questions:
1. Check the troubleshooting section
2. Review API logs on backend
3. Ensure all dependencies are installed

## 📄 License

MIT License - Feel free to modify and distribute

---

**Version**: 1.0.0  
**Last Updated**: 2026-04-26  
**Developer**: Abdikania796-sudo
