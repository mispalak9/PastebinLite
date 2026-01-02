# Pastebin-Lite

A simple, lightweight pastebin service built with Next.js, TypeScript, and Tailwind CSS. This application allows users to create text pastes with optional expiration times and view limits.

## Features

- Create text pastes with optional expiration time (TTL)
- Set a maximum number of views for each paste
- Clean, responsive UI built with Tailwind CSS
- Shareable links for each paste
- Automatic cleanup of expired pastes
- Support for deterministic time in test mode

## Tech Stack

- **Frontend**: Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes
- **Database**: 
  - Development: SQLite (in-memory)
  - Production: Vercel KV (Redis)
- **Deployment**: Vercel

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm or yarn
- Vercel CLI (optional, for deployment)

### Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/pastebin-lite.git
   cd pastebin-lite
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn
   ```

3. Run the development server:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Environment Variables

Create a `.env.local` file in the root directory with the following variables:

```env
# For local development (SQLite is used by default)
DATABASE_URL=file:./dev.db

# For production (Vercel KV)
KV_URL=your-vercel-kv-url
KV_REST_API_URL=your-vercel-kv-rest-url
KV_REST_API_TOKEN=your-vercel-kv-token
KV_REST_API_READ_ONLY_TOKEN=your-vercel-kv-read-only-token
```

## API Endpoints

### Health Check

- `GET /api/healthz` - Check if the service is running

### Create a Paste

- `POST /api/pastes` - Create a new paste

  **Request Body (JSON):**
  ```json
  {
    "content": "Your paste content here",
    "ttl_seconds": 3600,  // optional, expires in 1 hour
    "max_views": 10       // optional, maximum number of views
  }
  ```

  **Success Response (200 OK):**
  ```json
  {
    "id": "abc123xyz",
    "url": "https://your-app.vercel.app/p/abc123xyz"
  }
  ```

### Get a Paste

- `GET /api/pastes/:id` - Get a paste by ID

  **Success Response (200 OK):**
  ```json
  {
    "content": "Your paste content here",
    "remaining_views": 9,
    "expires_at": "2023-12-31T23:59:59.999Z"
  }
  ```

  **Error Response (404 Not Found):**
  ```json
  {
    "error": "Paste not found or expired"
  }
  ```

## View a Paste

- `GET /p/:id` - View a paste in the browser

## Testing

To run the test suite:

```bash
npm test
# or
yarn test
```

### Test Mode

When `TEST_MODE=1` is set, the application will use the `x-test-now-ms` header to determine the current time for testing purposes.

## Deployment

### Vercel

1. Push your code to a GitHub, GitLab, or Bitbucket repository
2. Import the repository to Vercel
3. Set up the required environment variables in the Vercel dashboard
4. Deploy!

## Persistence Layer

- **Development**: Uses SQLite with an in-memory database for simplicity during development.
- **Production**: Uses Vercel KV (Redis) for persistence across serverless function invocations.

## License

MIT

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
