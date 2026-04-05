# Log Error Analyzer

A React application built with Vite for analyzing TRCloud system logs, focusing on stock shortages and department separation.

## Features

- Upload and parse log files (.txt, .log)
- Analyze stock errors and insufficient inventory
- Filter by department, branch, and document type
- Visual dashboard with error statistics
- Export and copy log details

## Setup

1. Ensure Node.js (LTS version recommended) and npm are installed.
2. Navigate to the project directory:
   ```
   cd log-error-analyzer
   ```
3. Install dependencies:
   ```
   npm install
   ```
4. Start the development server:
   ```
   npm run dev
   ```
5. Open your browser to `http://localhost:5173`

## Build for Production

```
npm run build
```

The built files will be in the `dist` folder, ready for deployment.

## Dependencies

- React 18
- Vite
- Tailwind CSS
- Lucide React (icons)