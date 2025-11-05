# BrightFlow Logistics Platform

A comprehensive courier and logistics management platform built with Laravel and Livewire, featuring real-time GPS tracking, payment integration, and multi-channel notifications.

## Features

### 🚚 Customer Portal
- **Shipment Booking**: Easy-to-use multi-step booking form with price calculator
- **Real-time Tracking**: Live GPS tracking with progress indicators
- **Shipment History**: Complete history with receipts and invoices
- **Address Book**: Save frequently used addresses
- **Payment Integration**: Secure payments via Paystack

### 📱 Courier Dashboard
- **Assignment Management**: View and manage assigned shipments
- **Status Updates**: Update shipment status at each stage
- **Proof of Delivery**: Capture signatures, photos, and barcode scans
- **GPS Navigation**: Integrated navigation with Google Maps/Mapbox
- **Mobile App Support**: Full API support for mobile applications

### 🎛️ Admin Panel
- **Comprehensive Management**: Manage customers, couriers, shipments, and hubs
- **Auto-dispatch**: Intelligent shipment assignment
- **Bulk Operations**: Import/export shipments via CSV/Excel
- **Real-time Monitoring**: Live dashboard with KPIs
- **Analytics & Reports**: Detailed performance analytics

### 🌐 Real-time Features
- **GPS Tracking**: Live courier location updates
- **Push Notifications**: Real-time shipment updates
- **WebSocket Integration**: Live updates via Pusher
- **Geofencing**: Automatic delivery notifications

## Tech Stack

- **Backend**: Laravel 12.x with Livewire
- **Database**: PostgreSQL
- **Caching**: Redis
- **File Storage**: AWS S3
- **Real-time**: Pusher WebSockets
- **Payments**: Paystack
- **SMS**: Twilio
- **Maps**: Google Maps API
- **Frontend**: Tailwind CSS with Livewire Flux

## Requirements

- PHP 8.2+
- Composer
- Node.js 18+
- PostgreSQL 13+
- Redis 6+
- AWS S3 Account
- Pusher Account
- Paystack Account
- Twilio Account (for SMS)
- Google Maps API Key

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd logistic-website
```

### 2. Install Dependencies

```bash
# Install PHP dependencies
composer install

# Install Node.js dependencies
npm install
```

### 3. Environment Configuration

```bash
# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate
```

### 4. Configure Environment Variables

Edit `.env` file with your configuration:

```env
# Database Configuration
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=brightflow_logistics
DB_USERNAME=postgres
DB_PASSWORD=your_password

# Redis Configuration
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

# AWS S3 Configuration
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_DEFAULT_REGION=us-east-1
AWS_S3_BUCKET=your_bucket_name

# Pusher Configuration
PUSHER_APP_ID=your_app_id
PUSHER_APP_KEY=your_app_key
PUSHER_APP_SECRET=your_app_secret
PUSHER_APP_CLUSTER=mt1

# Paystack Configuration
PAYSTACK_PUBLIC_KEY=pk_test_your_public_key
PAYSTACK_SECRET_KEY=sk_test_your_secret_key
PAYSTACK_WEBHOOK_SECRET=your_webhook_secret

# Twilio Configuration
TWILIO_SID=your_account_sid
TWILIO_TOKEN=your_auth_token
TWILIO_FROM=+1234567890

# Google Maps API
GOOGLE_MAPS_API_KEY=your_google_maps_key
```

### 5. Database Setup

```bash
# Create database
createdb brightflow_logistics

# Run migrations
php artisan migrate

# Seed database (optional)
php artisan db:seed
```

### 6. Storage Setup

```bash
# Create storage link
php artisan storage:link

# Set up file permissions
chmod -R 775 storage
chmod -R 775 bootstrap/cache
```

### 7. Build Assets

```bash
# Development
npm run dev

# Production
npm run build
```

### 8. Start the Application

```bash
# Start Laravel development server
php artisan serve

# Start queue worker (in separate terminal)
php artisan queue:work

# Start WebSocket server (if using Laravel WebSockets)
php artisan websockets:serve
```

## API Documentation

### Authentication

The platform supports multiple authentication guards:

- **Customer API**: `/api/v1/customer/*` (Sanctum tokens)
- **Courier API**: `/api/v1/courier/*` (Sanctum tokens)
- **Admin API**: `/api/v1/admin/*` (Sanctum tokens)

### Key Endpoints

#### Customer Endpoints
```
POST /api/v1/customer/register
POST /api/v1/customer/login
GET  /api/v1/customer/dashboard
GET  /api/v1/customer/shipments
POST /api/v1/customer/shipments
POST /api/v1/customer/payments/shipments/{id}/initialize
```

#### Courier Endpoints
```
POST /api/v1/courier/login
GET  /api/v1/courier/dashboard
POST /api/v1/courier/tracking/location
POST /api/v1/courier/shipments/{id}/update-status
POST /api/v1/courier/shipments/{id}/complete-delivery
```

#### Tracking Endpoints
```
GET  /api/v1/tracking/{trackingNumber}
GET  /api/v1/tracking/{trackingNumber}/channels
POST /api/v1/courier/tracking/location
```

## Configuration

### Payment Configuration

Configure Paystack webhooks:
1. Login to your Paystack dashboard
2. Go to Settings > Webhooks
3. Add webhook URL: `https://yourdomain.com/payment/webhook`
4. Select events: `charge.success`, `charge.failed`

### Real-time Configuration

Configure Pusher channels:
1. Create a Pusher app
2. Add credentials to `.env`
3. Configure channels in `config/broadcasting.php`

### SMS Configuration

Configure Twilio:
1. Create Twilio account
2. Get Account SID and Auth Token
3. Purchase phone number
4. Add credentials to `.env`

## Deployment

### Production Checklist

- [ ] Set `APP_ENV=production`
- [ ] Set `APP_DEBUG=false`
- [ ] Configure production database
- [ ] Set up Redis server
- [ ] Configure AWS S3 bucket
- [ ] Set up SSL certificate
- [ ] Configure web server (Nginx/Apache)
- [ ] Set up queue workers with Supervisor
- [ ] Configure cron jobs
- [ ] Set up monitoring and logging

### Queue Workers

Set up Supervisor configuration:

```ini
[program:brightflow-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /path/to/artisan queue:work redis --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=8
redirect_stderr=true
stdout_logfile=/path/to/worker.log
stopwaitsecs=3600
```

### Cron Jobs

Add to crontab:

```bash
* * * * * cd /path/to/project && php artisan schedule:run >> /dev/null 2>&1
```

## Testing

```bash
# Run tests
php artisan test

# Run specific test suite
php artisan test --testsuite=Feature

# Run with coverage
php artisan test --coverage
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Run the test suite
6. Submit a pull request

## Security

If you discover any security vulnerabilities, please send an email to security@brightflowlogistics.com instead of using the issue tracker.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For support, email support@brightflowlogistics.com or join our Slack channel.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes.

---

Built with ❤️ by the BrightFlow Team
