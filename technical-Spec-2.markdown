# Technical Specification: Custom Design SDK and Polotno Studio Clone

## 1. Overview
This document provides a technical specification for building a custom Design SDK (referred to as CustomDesignSDK) that replicates the functionality of the Polotno SDK. The SDK will be a JavaScript library with React components for creating canvas-based graphic design editors. It will enable the development of applications like Polotno Studio, a web-based tool for creating graphical designs such as social media images, presentations, and YouTube thumbnails. The SDK will support drag-and-drop interfaces, template libraries, media integrations, and AI-powered features. The focus is on building everything from lower-level libraries without relying on the Polotno SDK itself.

The CustomDesignSDK will be built on Konva.js for canvas rendering and React for component-based UI. It will include a state management store, customizable components, and APIs for element manipulation, templates, exports, and integrations.

The application will use Next.js as the framework for building the frontend and handling server-side logic. Supabase will be used for the database, APIs, authentication, real-time features, and storage. This setup allows for a full-stack application that can run locally.

---

## 2. Functional Requirements

### 2.1 Core SDK Features
- **Canvas Rendering**: 2D canvas for drawing and manipulating elements like text, images, shapes, SVGs, lines, videos, and groups.
- **Element Manipulation**: Add, remove, resize, rotate, style, and layer elements with drag-and-drop support.
- **Template System**: Load, customize, and save pre-designed templates in JSON format.
- **Media Integration**: Upload local files, integrate with stock photo APIs (e.g., Unsplash), AI image generation (e.g., via external APIs like Stable Diffusion), and background removal.
- **Text Handling**: Rich text support with fonts (Google Fonts integration), styling, alignment, and animations.
- **Export Options**: Export to JPEG, PNG, PDF, JSON, and potentially video formats.
- **Layer Management**: Reorder, group, lock, and hide layers.
- **AI Features**: Background removal (using libraries like remove.bg API or canvas-based algorithms), smart resizing, and image generation.
- **Collaboration**: Real-time updates via Supabase Realtime (WebSockets).
- **Customization**: Theming, UI styles, and extensible side panels/toolbars.
- **Persistence**: Save and load designs to/from Supabase database.

### 2.2 Application Features (Using the SDK)
- **Editor Interface**: Drag-and-drop canvas with sidebar for assets, templates, text tools, and layers.
- **Authentication**: Optional user authentication via Supabase for saving designs.
- **Storage**: User-uploaded assets stored in Supabase Storage.
- **No Mandatory Authentication**: Core editing without login; auth for saving/collaboration.
- **Performance**: Smooth on desktops and mobiles.

### 2.3 Non-Functional Requirements
- **Performance**: Optimize for real-time rendering with minimal lag.
- **Accessibility**: Keyboard navigation, ARIA labels.
- **Scalability**: Handle complex designs with many elements; Supabase for backend scaling.
- **Cross-Browser**: Compatible with major browsers.
- **Open-Source**: Encourage community contributions.
- **Local Development**: Fully runnable locally with Supabase local instance.

---

## 3. Technical Architecture

### 3.1 Tech Stack
- **Core Library**:
  - **Konva.js**: For 2D canvas rendering and event handling.
  - **React-Konva**: React wrappers for Konva nodes.
- **Frontend Framework**:
  - **Next.js**: For building the application with React, API routes, and server-side rendering (if needed).
  - **React**: For UI components and state management.
  - **MobX or Redux**: For centralized state management (store).
  - **CSS Framework**: Tailwind CSS for styling.
- **Backend/Database**:
  - **Supabase**: Provides PostgreSQL database, authentication, real-time subscriptions, storage, and Edge Functions (for custom APIs if needed).
- **External Libraries**:
  - **html2canvas or dom-to-image**: For image exports.
  - **jsPDF**: For PDF exports.
  - **Socket.IO** (optional fallback; prefer Supabase Realtime).
  - **@supabase/supabase-js**: Client library for interacting with Supabase.
- **Integrations**:
  - **Unsplash API**: Stock images.
  - **Google Fonts API**: Dynamic font loading.
  - **Lexica or similar API**: AI image generation.
  - **Remove.bg API or ml5.js**: Background removal.
- **Build Tools**:
  - **Vite or Next.js built-in**: For bundling.
  - **TypeScript**: For type safety.

### 3.2 SDK Components
- **Store**: Centralized state manager (using MobX) for design data, synced with Supabase for persistence.
  - Methods: `addElement`, `removeElement`, `updateElement`, `addPage`, `setActivePage`, `loadJSON`, `toJSON`, `saveToSupabase`, `loadFromSupabase`.
- **Canvas/Workspace Component**: React component rendering the Konva stage.
  - Props: `store`, `width`, `height`, `backgroundColor`.
- **Element Nodes**: Konva-based nodes for each type.
  - TextNode: Supports rich text with spans.
  - ImageNode: Lazy loading, cropping.
  - ShapeNode: Rect, Circle, etc.
  - SVGNode, VideoNode, GroupNode.
- **SidePanel Component**: Tabbed interface for tools.
  - Extensible tabs: Templates, Assets, Layers, Text.
- **Toolbar Component**: Buttons for undo/redo, zoom, export.
- **Export Module**: Functions like `exportToImage`, `exportToPDF`, `exportToJSON`.

### 3.3 System Design
- **Data Model** (Supabase Database Schema):
  - **designs Table**: Stores user designs.
    - Columns: id (uuid, primary key), user_id (uuid, foreign key to auth.users), json_data (jsonb), created_at (timestamptz), updated_at (timestamptz).
  - **templates Table**: Pre-built templates.
    - Columns: id (uuid), name (text), json_data (jsonb), category (text).
  - **assets Table**: User-uploaded assets metadata.
    - Columns: id (uuid), user_id (uuid), file_path (text), mime_type (text), uploaded_at (timestamptz).
- **Rendering Pipeline**:
  - Store changes trigger re-renders via observers.
  - Konva Stage contains Layers for elements.
  - Real-time sync: Use Supabase Realtime to broadcast changes for collaboration.
- **Event Handling**:
  - Drag, resize, select events on Konva nodes.
  - Transformers for multi-select and editing.
  - Sync updates to Supabase via client.
- **Templates**:
  - JSON-based templates loaded from Supabase into store.
  - Dynamic variables for placeholders.
- **AI Integrations**:
  - Background removal: Canvas pixel manipulation or API calls.
  - Image generation: Async API fetches.
- **APIs**:
  - Use Supabase client for CRUD operations on database.
  - Storage: Upload/download files via Supabase Storage API.
  - Auth: Supabase Auth for user management.
  - Custom APIs: If needed, use Next.js API routes or Supabase Edge Functions.

### 3.4 Backend Architecture (Supabase)
- **Database**: PostgreSQL via Supabase for storing designs, templates, and metadata.
- **Authentication**: Supabase Auth (email/password, OAuth) for user sessions.
- **Storage**: Supabase Storage for assets (images, etc.), with public/private buckets.
- **Realtime**: Subscriptions for live collaboration on designs.
- **APIs**: Supabase provides REST and GraphQL APIs; use JavaScript client in Next.js.

---

## 4. Development Guidelines

### 4.1 Local Setup
1. **Install Dependencies**:
   - Node.js (v18+).
   - Supabase CLI: `npm install -g supabase`.
   - Docker (for local Supabase).

2. **Initialize Supabase Locally**:
   - Run `supabase init` to create a new project.
   - Run `supabase start` to start local Supabase services (DB, Auth, Storage, etc.).
   - Note the local URLs: API URL (http://localhost:54321), DB URL (postgresql://postgres:postgres@localhost:54322/postgres), Anon Key.
   - Create tables via Supabase Studio (http://localhost:54323) or migrations.

3. **Set Up Next.js Project**:
   - Create app: `npx create-next-app@latest design-studio --typescript --tailwind --eslint`.
   - Install SDK dependencies: `npm install konva react-konva mobx mobx-react html2canvas jspdf @supabase/supabase-js`.
   - Configure environment variables in `.env.local`:
     ```
     NEXT_PUBLIC_SUPABASE_URL=http://localhost:54321
     NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-from-supabase-start
     ```

4. **Implement Store with Supabase**:
   - ```typescript
     import { makeObservable, observable, action } from 'mobx';
     import { createClient } from '@supabase/supabase-js';
     const supabase = createClient(process.env.NEXT_PUBLIC_SUPABASE_URL!, process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!);

     class DesignStore {
       pages = [];
       activePageId = null;
       constructor() { makeObservable(this, { pages: observable, addPage: action }); }
       async saveToSupabase(designId: string) {
         const json = this.toJSON();
         const { data, error } = await supabase.from('designs').upsert({ id: designId, json_data: json });
         // Handle error
       }
       async loadFromSupabase(designId: string) {
         const { data, error } = await supabase.from('designs').select('json_data').eq('id', designId).single();
         if (data) this.loadJSON(data.json_data);
       }
       // Other methods...
     }
     ```

5. **Real-Time Collaboration**:
   - Subscribe to changes:
     ```typescript
     supabase.channel('design-channel').on('postgres_changes', { event: 'UPDATE', schema: 'public', table: 'designs' }, payload => {
       // Update store with payload.new.json_data
     }).subscribe();
     ```

6. **Asset Upload**:
   - Use Supabase Storage:
     ```typescript
     async function uploadAsset(file: File) {
       const { data, error } = await supabase.storage.from('assets').upload(`user/${file.name}`, file);
       // Return public URL
     }
     ```

### 4.2 Building the Application
- Use the CustomDesignSDK in Next.js pages/components.
- `pages/index.tsx`: Initialize store, render Workspace, SidePanel, Toolbar.
- Custom panels: Extend SidePanel with custom tabs.
- Exports: As before, but save exported files to Supabase Storage if needed.
- Authentication: Use Supabase Auth helpers in Next.js.

### 4.3 Best Practices
- **Modularity**: Each element type in separate files.
- **Performance**: Use Konva's caching and batch updates; Supabase for efficient queries.
- **Security**: Enable Row Level Security (RLS) in Supabase for data access.
- **Testing**: Jest for units, React Testing Library for components; test Supabase interactions with mocks.
- **Error Handling**: Validate element data, handle API failures.

---

## 5. Deployment

### 5.1 SDK Packaging
- Build as NPM package: Configure `package.json` with exports.
- Publish to NPM or GitHub.

### 5.2 Application Hosting
- Deploy Next.js to Vercel (integrates well with Supabase).
- Supabase: Use hosted instance for production.
- CI/CD with GitHub Actions.

---

## 6. Security Considerations
- Sanitize user inputs for text/SVG to prevent XSS.
- Secure API keys in environment variables.
- Use Supabase RLS to control data access.
- CORS for Next.js API routes.

---

## 7. Scalability
- Optimize store observers to avoid unnecessary re-renders.
- Lazy load assets from Supabase Storage.
- Use Supabase's scaling features for DB and storage.

---

## 8. Future Enhancements
- Video editing support.
- More AI features (e.g., auto-layout).
- Mobile optimizations.

---

## 9. References Refer to Archon MCP
- Konva.js Docs: https://konvajs.org/docs
- React-Konva: https://github.com/konvajs/react-konva
- MobX: https://mobx.js.org
- BluePrint UI: https://blueprintjs.com/docs/ 
- Supabase Docs: https://supabase.com/docs
- Next.js Docs: https://nextjs.org/docs
- Unsplash API: https://unsplash.com/developers
- Google Fonts: https://developers.google.com/fonts
- AI Image:  https://ai.google.dev/gemini-api/docs/image-generation
- AI Text: https://ai.google.dev/gemini-api/docs/text-generation
- AI Gemini:  https://ai.google.dev/gemini-api/docs
- PPT export: https://gitbrent.github.io/PptxGenJS/docs/introduction/
- IconSources: https://www.npmjs.com/package/@meronex/icons
- IconSources: https://www.npmjs.com/package/@blueprintjs/icons
- IconSources: https://icons.meronex.com

