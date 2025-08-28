# Custom Design SDK

A JavaScript/TypeScript SDK for building canvas-based graphic design applications similar to Polotno Studio. Create presentations, social media graphics, and digital storytelling with AI-powered features.

## Features

- **Canvas Rendering**: 2D canvas with Konva.js for drawing and manipulating elements
- **React Integration**: React components for building design editors  
- **Element Manipulation**: Drag-and-drop support for text, images, shapes, SVGs, videos
- **Template System**: JSON-based templates with dynamic variables
- **Media Integration**: Stock photos (Unsplash), AI image generation, file uploads
- **Export Options**: PNG, JPEG, PDF, PPT, HTML exports
- **Real-time Collaboration**: Live updates via Supabase
- **AI Features**: Background removal, smart resizing, image generation

## Tech Stack

- **Frontend**: React, Next.js, TypeScript, Tailwind CSS
- **Canvas**: Konva.js, React-Konva
- **Backend**: Supabase (Database, Auth, Storage, Realtime)
- **State Management**: MobX
- **Build Tools**: Next.js, TypeScript

## Getting Started

```bash
# Install dependencies
npm install

# Start local Supabase
supabase start

# Run development server
npm run dev
```

## Documentation

- [Functional Specification](./DesignSDK-functional-spec.md)
- [Technical Specification](./technical-Spec-2.markdown)

## License

MIT