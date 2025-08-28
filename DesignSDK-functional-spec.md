# **Design and presenation engine to be built by AI for developers and teams to programmatically create, customize, and integrate visual content into applications, as well to output and create digital storytelling that is dynamic animations. Enabling different applications to take and reuse as they require. Many different applications need to be able to plug into this framework and be able to build sequential and modular stories based on data, images, videos, fonts, etc.  The users are sales teams, marketing teams, a working standalone version.  Imagine PowerPoint but better anc can be integrated within WebApplications as a way to present data in dynamic animated ways**

Based on URL: [https://studio.polotno.com](https://studio.polotno.com)

*V1.1   c*
---

## Main Navigation and Top Bar
![Main Navigation](polotno-images/main-navigation.png)
- **File Button:** Access file operations (save, open, new, etc.)
- **Document Title:** "Untitled Design" (editable)
- **For developers Button:** Access API documentation or integration features
- **Beautify Button:** Apply automatic design improvements
- **Download Button:** Export the current design
- **Additional Icon Buttons:** Various utility functions

---

## Left Sidebar Navigation
- **My Designs:** Access saved designs
- **Templates:** Browse and apply design templates
- **Text:** Add and edit text elements
- **Photos:** Browse and add stock photos (from Unsplash)
- **Icons:** Add icon elements
- **Olfactive Pyramid:** Add Olfactive Pyramid elements for storytelling
- **Ingredients Product Cards:** Add Ingredient elements
- **Shapes:** Add geometric shapes
- **Upload:** Upload custom assets
- **Videos:** Add video elements
- **Background:** Set canvas background
- **Layers:** Manage layer stack
- **Resize:** Adjust canvas dimensions
- **Quotes:** Add quote elements
- **QR code:** Generate QR codes
- **AI Img:** AI-powered image generation
- **Admin:** Admin menu to control all sections

---

## Current Interface State Analysis

### Top Navigation Bar Elements
- **File Menu Button:** Located at top-left, provides file operations
- **Document Title:** "Untitled Design" - editable text field
- **For developers Button:** Links to API documentation
- **Beautify Button:** Automatic design enhancement feature
- **Download Button:** Export functionality
- **Additional Controls:** Various utility buttons

### Left Sidebar Structure
The sidebar contains navigation elements for different design tools:
- **My Designs** - User's saved designs
- **Templates** - Pre-designed templates
- **Text** - Text editing tools
- **Photos** - Stock photo library (currently active)
- **Icons** - Icon library
- **Olfactive Pyramid:** Add Olfactive Pyramid elements for storytelling (Givaudan Olfactive Pyramid templates, based on Olfactive families of Ingredients)
- **Ingredients Product Cards:** Add Ingredient elements, Ingredient information.
- **Shapes** - Geometric shapes
- **Upload** - File upload functionality
- **Videos** - Video elements
- **Background** - Background customization
- **Layers** - Layer management
- **Resize** - Canvas resizing
- **Quotes** - Quote elements
- **Pyramid** - Olfactive Pyramid templates
- **QR code** - QR code generation
- **AI Img** - AI image generation

### Photos Tab
![Photos Tab](polotno-images/photos-tab.png)
- **Search Box:** "Search..." - Search functionality for photos
- **Product image search:** "Search..." - Search functionality for photos products, marketing images for brands etc.
- **Photo Grid:** Multiple photo thumbnails displayed
- **Photo Upload:** Upload photos from local drive
- **Photo Attribution:** Each photo shows photographer name and Unsplash link
- **Photographers Currently Displayed:**
 

### Text Tab
![Text Tab](polotno-images/text-tab.png)
- **Search Box:** "Search..." - Search functionality for text elements
- **Checkbox:** "Show templates with the same size" (checked) - Filter option
- **Text Element Grid:** Multiple text element thumbnails displayed
- **Text Templates:** Various text styles and layouts available
- **Template Filtering:** Option to show templates matching current canvas size

### Templates Tab
![Templates Tab](polotno-images/templates-tab.png)
- **Search Box:** "Search..." - Search functionality for templates
- **Template Grid:** Extensive collection of design templates
- **Template Categories:** Various template types and styles
- **Template Selection:** Click any template thumbnail to apply to canvas
- **Template Preview:** Visual preview of template designs

---

## Tab: My Designs
![My Designs Tab](polotno-images/my-designs-tab.png)
- **Create New Design Button:** Start a new blank design
- **Warning Message:** "Warning! Your data is saved locally only."
- **Enable Cloud Storage Button:** Upgrade to cloud storage for data persistence
- **Design Thumbnails:** Previously saved designs
- **Design Titles:** "Untitled" and "Untitled Design" (editable)
- **Delete Buttons:** Remove saved designs
- **Pagination:** "<" button for navigating through saved designs

---

## Tab: Icons
![Icons Tab](polotno-images/icons-tab.png)
- **Search Box:** "Search..." - Search for specific icons
- **Icon Grid:** Multiple icon thumbnails
- **Icon Categories:** Various icon types and styles
- **Icon Selection:** Click any icon thumbnail to add to canvas
- **Pagination:** "<" button for navigating through icon pages
- **IconSources:** "" https://www.npmjs.com/package/@meronex/icons
- **IconSources-Admin:** "" Add, remove, bulk upload of vectors

---

## Tab: Shapes
![Shapes Tab](polotno-images/shapes-tab.png)
- **Lines Section:** Various line styles and patterns
- **Shapes Section:** Geometric shapes and graphics
- **Shape Categories:** Different types of shapes available
- **Shape Selection:** Click any shape thumbnail to add to canvas
- **Pagination:** "<" button for navigating through shape pages
- **Shape crop:** "" Crop function using shapes and images like Adobe
- **Shape Admin:** "" button for navigating through shape pages



---

## Tab: Upload
![Upload Tab](polotno-images/upload-tab.png)
- **Upload Area:** Drag and drop or click to upload files
- **File Support:** Images, videos, and other media files
- **Uploaded Files:** Previously uploaded assets
- **File Management:** Delete or reuse uploaded files
- **Pagination:** "<" button for navigating through uploaded files

---

## Tab: Videos
![Videos Tab](polotno-images/videos-tab.png)
- **Video Library:** Collection of video elements
- **Video Categories:** Different types of videos
- **Video Selection:** Click any video thumbnail to add to canvas
- **Video Controls:** Play, pause, and adjust video settings
- **Pagination:** "<" button for navigating through video pages

---

## Tab: Background
![Background Tab](polotno-images/background-tab.png)
- **Background Library:** Collection of background images and patterns
- **Background Categories:** Different types of backgrounds
- **Background Selection:** Click any background thumbnail to apply to canvas
- **Background Customization:** Adjust opacity, position, and scaling
- **Pagination:** "<" button for navigating through background pages

---

## Tab: Layers
![Layers Tab](polotno-images/layers-tab.png)
- **Layer Panel:** List of all elements on the canvas
- **Layer Management:** Reorder, hide, lock, or delete layers
- **Layer Visibility:** Toggle visibility of individual layers
- **Layer Locking:** Prevent accidental editing of layers
- **Layer Stacking:** Drag to reorder layer hierarchy

---

## Tab: Resize
![Resize Tab](polotno-images/resize-tab.png)
- **Canvas Size Options:** Preset canvas dimensions
- **Custom Size Input:** Enter custom width and height
- **Aspect Ratio:** Maintain or change aspect ratio
- **Size Presets:** Common sizes (social media, print, etc.)
- **Apply Changes:** Confirm canvas resizing

---

## Tab: Quotes
![Quotes Tab](polotno-images/quotes-tab.png)
- **Search Box:** "Search..." - Search for specific quotes
- **Category Buttons:** Love, Movies, Life, History, War, Political, Time, Music, Sport, Business, Think, Travel, Work, Science, Religions, Money, Funny
- **Quote Text:** Display of quote content with attribution
- **Quote Selection:** Click any quote to add to canvas
- **Quote Styling:** Various text styles and layouts for quotes
- **Pagination:** "<" button for navigating through quote pages

---

## Tab: QR Code
![QR Code Tab](polotno-images/qr-code-tab.png)
- **Heading:** "QR code"
- **Description:** "Generate QR code with any URL you want."
- **URL Input Box:** "Paste URL here" - Enter the URL to encode
- **Add New QR Code Button:** Generate QR code from entered URL
- **QR Code Display:** Shows generated QR code
- **QR Code Customization:** Adjust size, color, and style

---

## Tab: AI Img
![AI Img Tab](polotno-images/ai-img-tab.png)
- **AI Image Generation:** Create images using artificial intelligence
- **Prompt Input:** Enter text description for desired image
- **Style Options:** Choose from various AI art styles
- **Generate Button:** Create AI-generated image
- **Generated Images:** Display of AI-created images
- **Image Selection:** Click any generated image to add to canvas

---

## Canvas Controls (Bottom Bar)
![Canvas Controls](polotno-images/canvas-controls.png)
- **Position Button:** (disabled) - Adjust element positioning
- **Timeline Control:** "5.0s" - Animation or timing control
- **Zoom Control:** "37%" - Current zoom level
- **Pages Button:** Manage multiple pages
- **Additional Controls:** Various editing and navigation buttons

### Bottom Control Bar
- **Navigation:** "<" button for pagination
- **Timeline Control:** "5.0s" - Animation or timing control
- **Position Button:** (disabled) - Element positioning control
- **Zoom Control:** "37%" - Current zoom level display
- **Pages Button:** Multi-page document management
- **Additional Controls:** Various editing and navigation buttons

### Canvas Area
![Canvas Area](polotno-images/canvas-area.png)
- **Main Design Canvas:** Central workspace for creating and editing designs
- **Document:** The current design workspace
- **Current Zoom:** 37% zoom level
- **Timeline:** 5.0 second duration setting

---

## Detailed Function Specifications

### File Operations
- **New Design:** Create a new blank design
- **Open Design:** Load existing designs
- **Save Design:** Save current work
- **Export Options:** Multiple export formats via Download button

### Photo Integration
- **Unsplash Integration:** Direct access to high-quality stock photos
- **Photo Search:** Search functionality with "Search..." placeholder
- **Photo Attribution:** Automatic credit to photographers with links
- **Photo Selection:** Click any photo thumbnail to add to canvas
- **Photographer Links:** Direct links to photographer profiles on Unsplash

### Design Elements
- **Icons:** Add icon library elements
- **Shapes:** Geometric shapes and graphics
- **Uploads:** Custom image uploads
- **Videos:** Video element support
- **Quotes:** Pre-designed quote layouts
- **QR Codes:** Generate custom QR codes

### AI Features
- **AI Image Generation:** Create images using AI
- **Beautify:** Automatic design enhancement
- **Smart Suggestions:** AI-powered design recommendations

### Canvas Management
- **Layers:** Layer-based editing system
- **Background:** Canvas background customization
- **Resize:** Canvas dimension adjustment
- **Pages:** Multi-page design support
- **Zoom Control:** 37% current zoom level
- **Timeline:** 5.0 second animation duration

### Export and Sharing
- **Download:** Export in various formats, PNG, PPT, HTML.
- **API Access:** Programmatic access via "For developers" button
- **Sharing:** Share designs with others

---

## User Workflows

### Creating a New Design
1. Click "File" → "New Design"
2. Choose template or start blank
3. Add elements from sidebar
4. Customize and arrange
5. Save or export

### Adding Photos
1. Navigate to "Photos" tab (currently active)
2. Search for desired image using search box
3. Click photo thumbnail
4. Photo appears on canvas
5. Adjust size and position

### Text Editing
1. Click "Text" tab in sidebar
2. Choose text type
3. Add to canvas
4. Edit content and styling
5. Position as needed

### Generating QR Codes
1. Click "QR code" tab in sidebar
2. Enter URL in input box
3. Generate QR code
4. QR code appears on canvas
5. Customize size and style

### Using AI Image Generation
1. Click "AI Img" tab in sidebar
2. Enter text description
3. Choose style options
4. Generate image
5. Select generated image to add to canvas

### Managing Layers
1. Click "Layers" tab in sidebar
2. View layer hierarchy
3. Reorder by dragging
4. Toggle visibility
5. Lock/unlock layers

### Exporting Designs
1. Click "Download" button in top bar
2. Choose format (PNG, JPG, PDF, etc.)
3. Select quality settings
4. Download file

---

## Technical Specifications

### Interface Elements
- **Search Functionality:** Available in Photos, Icons, Text, and Templates tabs with "Search..." placeholder
- **Pagination:** "<" button for navigating through content
- **Button States:** Some buttons are disabled (Position, various control buttons)
- **Zoom Control:** Current zoom level displayed as percentage
- **Timeline Control:** Animation duration setting (5.0s)
- **Filter Options:** Checkbox for "Show templates with the same size" in Text tab

### Photo Library Details
- **Source:** Unsplash integration, and Pexels
- **Attribution:** Required with photographer links
- **Search:** Text-based search functionality
- **Grid Layout:** Multiple photos displayed in grid format
- **Photographer Links:** Direct links to Unsplash profiles
- **Photo Tags:** Metadata Tags, which are used in Search

### Video Library Details
- **Source:** Pexels integration
- **Attribution:** Required with Pexels links
- **Search:** Text-based search functionality
- **Grid Layout:** Multiple videos displayed in grid format
- **Photographer Links:** Direct links to pexels profiles
- **Video Tags:** Metadata Tags, which are used in Search

### Text Library Details
- **Search:** Text-based search functionality
- **Filtering:** "Show templates with the same size" checkbox option
- **Grid Layout:** Multiple text element thumbnails
- **Template Categories:** Various text styles and layouts
- **Size Matching:** Option to filter by current canvas dimensions

### Template Library Details
- **Search:** Text-based search functionality
- **Grid Layout:** Extensive collection of design templates
- **Template Categories:** Various design types and styles
- **Preview:** Visual preview of template designs
- **Application:** Click to apply template to canvas

### Canvas Controls
- **Zoom Level:** 37% (adjustable)
- **Timeline:** 5.0 second duration
- **Position Control:** Available but currently disabled
- **Page Management:** Multi-page support via "Pages" button

### Admin Controls
- **Admin role:** Able to configure, add, change elements of the application
- **Photos-Admin:** Admin Role can delete, add change Photos
- **Text-Admin:** Admin Role can delete, add change fonts. Function upload fonts
- **Template-Admin:** Admin Role can delete, add change templates, like Backgounds, Logos, Category templates (FineFragrance, Oral Care, etc) Corporate templates.
- **Canvas-Admin:** Control canvas sizes and templated Admin Role can delete, add change canvas sizes, templates and names.  Like 16x9, Pinterest, etc.
- **AI-Admin:** Control AI API for Video and Image management.  So Admin controls the AI engine being used.
- **API-Admin:** Control the APIs being used, for example Google Font API https://developers.google.com/fonts
- **Tags:** Metadata Tags, which are used in Search, associated to each section
- **Rules Ontoligies:** Managment of Ontologies, like Olfactive families, sub families, sub-sub-families.


---

## Notes
- This specification is based on live interface analysis
- Photos tab is currently active with Unsplash integration
- Some controls are disabled based on current state
- Zoom level is set to 37%
- Timeline duration is set to 5.0 seconds
- Photo attribution is mandatory with Unsplash links
- Search functionality available in Photos tab
- Pagination controls present for content navigation 