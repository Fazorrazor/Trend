# Trend - ITSM Incident Analytics Dashboard

Web-based IT Service Management (ITSM) analytics dashboard for importing incident datasets, analyzing category trends, mapping incident clusters, and exploring pivot tables.

## Features

- **Data Import:** Parse and ingest CSV and Excel incident exports (`DataImportView`, PapaParse, SheetJS).
- **Trend and Cluster Views:** Inspect incident volume patterns by category and cluster (`CategoryTrendAnalysis`, `ClusterMappingView`, Recharts).
- **Pivot Table Analysis:** Interactive cross-tabulation of incident records (`PivotTableView`, `react-pivottable`).
- **Editable Findings and Methodology:** Record key findings, detailed analysis notes, and analysis methodology (`EditableKeyFindings`, `EditableDetailedAnalysis`, `AnalysisMethodology`).
- **History and Onboarding:** Track historical uploads (`DataHistoryView`) with guided first-run walkthroughs (`react-joyride`).

## Tech Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, TanStack Query, Recharts
- **Data Processing:** PapaParse, XLSX, PivotTable
- **Backend and Storage:** Supabase, Node.js/TypeScript server (`server/`)

## Local Development

1. Clone the repository and install frontend dependencies:
   ```bash
   git clone https://github.com/Fazorrazor/Trend.git
   cd Trend
   npm install
   ```

2. Copy `.env.example` to `.env` and fill in your environment values.

3. Start the frontend development server:
   ```bash
   npm run dev
   ```

See `server/SETUP.md` and `DEPLOYMENT_GUIDE.md` for backend database setup and deployment steps.

## Available Scripts

- `npm run dev` - Start the Vite development server
- `npm run typecheck` - Run TypeScript type checks
- `npm run lint` - Run ESLint
- `npm run build` - Build the production bundle
- `npm run deploy` - Deploy the built output to GitHub Pages
