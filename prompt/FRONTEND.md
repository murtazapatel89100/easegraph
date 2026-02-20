# Frontend Generation Task

You are a senior frontend engineer.

Generate a production-ready frontend for a web application with the following specifications:

---

## 🧠 App Overview

This is a **Data Visualization Report Generator** web application.

Users can:
- Upload a CSV file
- Automatically generate multiple graphs (histogram, bar chart, heatmap, etc.)
- Receive a generated PDF report from a FastAPI backend

The frontend must ONLY handle UI and API interaction.
No backend logic.

---

# 🛠 Tech Stack Requirements

- Framework: **Next.js 15 (App Router)**
- Language: **TypeScript**
- Styling: **Tailwind CSS**
- Data Fetching & Async State: **TanStack Query (React Query)**
- State Management: React hooks only
- No UI libraries (no MUI, ShadCN, Chakra, etc.)
- Functional components only
- Fully responsive
- Clean architecture

---

# 📦 Required Dependencies

Use:

- @tanstack/react-query
- React hooks
- Native fetch API

Set up:
- QueryClient
- QueryClientProvider (in root layout)
- Proper mutation handling for file upload

---

# 📄 Page Requirements

## 1️⃣ Landing Page ("/")

### Hero Section
- App Name: **InsightPDF**
- Tagline: *"Upload CSV. Generate Graphs. Download Reports."*
- CTA Button → routes to `/generate`

### About Section
Explain:
- What the app does
- How it works (3 steps)
- Types of graphs generated

Modern SaaS-style UI.

---

## 2️⃣ Generate Page ("/generate")

### CSV Upload Section
- Drag-and-drop upload
- Accept only `.csv`
- Display selected file name
- Show validation errors

### Graph Options Section
Checkboxes:
- Histogram
- Bar Chart
- Correlation Heatmap
- Box Plot
- Line Chart

### Generate Button
- Disabled until CSV is uploaded
- On click:
  - Uses TanStack `useMutation`
  - Sends POST request to:
    `http://localhost:8000/generate-report`
  - Sends file as `FormData`
  - Accepts `application/pdf`
  - Converts response to `Blob`
  - Automatically downloads PDF
  - Handles:
    - Loading state
    - Error state
    - Success state

---

# 🔌 API Integration Requirements

Implement upload using TanStack Query `useMutation`.

Mutation must:
- Send FormData
- Handle HTTP errors properly
- Throw errors for non-200 responses
- Provide loading and error UI feedback

---

# 📁 Folder Structure

/app
  layout.tsx
  page.tsx
  /generate
    page.tsx
  /components
    FileUpload.tsx
    GraphOptions.tsx
    GenerateButton.tsx
    LoadingSpinner.tsx
  /lib
    queryClient.ts

---

# 🎨 UI Requirements

- Clean SaaS style
- Soft shadows
- Rounded corners
- Proper spacing
- Accessible inputs
- Responsive (mobile-first)
- Clear loading spinner
- Clear error messages
- Disable button while loading

---

# 🚨 Constraints

- No backend code
- No mock data
- No console.log placeholders
- No unused imports
- No any types (strict TypeScript)
- Clean separation of concerns
- Production-ready code only

---

# 🎯 Deliverables

Output:

1. Folder structure
2. All files with complete code
3. TanStack Query properly configured
4. Fully working upload flow
5. Clean TypeScript types
6. Ready to run in a fresh Next.js 15 project

End of instructions.