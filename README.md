# React Vite Seed

A minimal React seed project built with Vite, inspired by `create-react-app`.

## Features

- React 19
- Vite for fast development and optimized builds
- Minimal dependencies
- Single root page architecture
- Ready for Amazon S3 deployment

## Requirements

- Node 20 or higher

## Getting Started

### Installation

```bash
npm install
```

### Development

Start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Build

Create a production build:

```bash
npm run build
```

The build output will be in the `dist` folder.

### Preview

Preview the production build locally:

```bash
npm run preview
```

## Deployment to Amazon S3

After building your project, you can deploy the `dist` folder to Amazon S3:

1. Build your project:
   ```bash
   npm run build
   ```

2. Upload the contents of the `dist` folder to your S3 bucket:
   ```bash
   aws s3 sync dist/ s3://your-bucket-name --delete
   ```

3. Configure your S3 bucket for static website hosting:
   - Enable static website hosting in the bucket properties
   - Set `index.html` as the index document
   - Set `index.html` as the error document (for client-side routing)

4. Make sure your bucket policy allows public read access:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::your-bucket-name/*"
       }
     ]
   }
   ```

## Project Structure

```
react-vite-seed/
├── src/
│   ├── App.js          # Main application component
│   └── main.jsx        # Application entry point
├── public/             # Static assets
├── index.html          # HTML template
├── vite.config.js      # Vite configuration
└── package.json        # Project dependencies
```

## Customization

Edit `src/App.js` to customize your application. The changes will hot-reload automatically during development.
