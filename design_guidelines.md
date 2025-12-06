# Design Guidelines: Telemetry Data Transformation Tool

## Design Approach
**Design System:** Material Design with code-editor aesthetics (VSCode/GitHub inspired)
**Rationale:** Developer-focused utility tool requiring clarity, efficiency, and familiar patterns for technical users. Clean, functional interface that prioritizes data visibility and workflow efficiency.

## Core Design Principles
1. **Clarity First:** Technical data must be immediately readable
2. **Efficient Workflow:** Minimize clicks, maximize visibility
3. **Familiar Patterns:** Use conventions from code editors and dev tools
4. **Responsive Data Display:** Adapt to varying JSON payload sizes

## Typography System

**Primary Font:** 'Inter' (UI elements) via Google Fonts
**Monospace Font:** 'JetBrains Mono' or 'Fira Code' (JSON display) via Google Fonts

**Hierarchy:**
- Page Title: text-3xl font-semibold
- Section Headers: text-xl font-medium
- Labels/Helper Text: text-sm font-medium
- JSON Display: text-sm font-mono leading-relaxed
- Button Text: text-base font-medium
- Status Messages: text-sm font-normal

## Layout System

**Spacing Primitives:** Tailwind units of 2, 4, 6, and 8 (e.g., p-4, mb-6, gap-8)

**Page Structure:**
- Container: max-w-7xl mx-auto px-6 py-8
- Header section: mb-8
- Main content area: Grid-based responsive layout
- Component spacing: Standard gap-6 between major sections

**Responsive Breakpoints:**
- Mobile (base): Single column, stacked views
- Tablet (md:): Two-column for side-by-side when data loaded
- Desktop (lg:): Full multi-panel layout

## Component Library

### 1. Header Section
- App title and tagline (left-aligned)
- Compact, no excessive vertical space (py-6)
- Optional: Format info badge showing supported formats

### 2. Upload Area (Initial State)
- Large drop zone: Dashed border (border-2 border-dashed), rounded-lg
- Center-aligned upload icon and instructional text
- Minimum height: min-h-[400px] for generous target area
- File input button: Secondary style, positioned below drop zone
- Accepted format indicator: "JSON files only (.json)"

### 3. Data Display Panels (After Upload)
**Side-by-Side Layout (Desktop):**
- Two-column grid: grid-cols-1 lg:grid-cols-2 gap-6
- Left: "Original Data" panel
- Right: "Transformed Data" panel

**Panel Structure:**
- Header bar with format label and detected format badge
- JSON viewer: Syntax-highlighted, scrollable container
- Background: Subtle code-editor style (light gray/near-white)
- Border: Thin border (border) with rounded corners (rounded-lg)
- Internal padding: p-6
- Max height: max-h-[600px] with overflow-y-auto

### 4. Control Bar (Between/Below Panels)
- Download button: Primary style, prominent placement
- Reset/Clear button: Ghost/text style
- Format detection status indicator
- Transformation statistics (e.g., "5 messages transformed")

### 5. JSON Syntax Highlighting
**Visual Treatment (Non-Color):**
- Use font-weight variations for keys vs values
- Proper indentation (4-space or 2-space)
- Line numbers in gutter (optional, enhances dev tool feel)
- Bracket matching guides (subtle vertical lines)

### 6. Buttons
**Primary (Download/Transform):**
- Solid fill, rounded-md, px-6 py-3
- Medium weight text
- Slight shadow for depth

**Secondary (Upload):**
- Outlined style, border-2
- Same padding as primary
- Hover state: Subtle background

**Ghost (Reset/Clear):**
- No border, minimal padding (px-4 py-2)
- Underline on hover

### 7. Status & Feedback
- Success banner: Full-width, rounded-lg, p-4, mb-6
- Error messages: Inline below upload area, text-sm
- Loading states: Spinner with "Processing..." text
- Format detection badge: Pill shape (rounded-full), px-3 py-1, text-xs

### 8. Empty States
- Large icon (upload cloud/file)
- Primary heading: "Upload JSON Data"
- Descriptive text: Supported formats explanation
- CTA button below text

## Interaction Patterns

### Upload Flow
1. Drag-and-drop with visual feedback (border style change on drag-over)
2. File validation immediate feedback
3. Smooth transition from upload area to data panels
4. Format auto-detection with visible indicator

### Data Display
- Syntax highlighting applied instantly
- Smooth scroll for long JSON files
- Collapsible/expandable JSON sections (optional accordion)
- Copy-to-clipboard for both panels

### Transformation
- Automatic transformation on upload completion
- Real-time timestamp conversion display
- Clear differentiation between formats in panel headers

## Responsive Behavior

**Mobile (base):**
- Stacked layout: Upload → Original → Transformed
- Reduced padding (p-4)
- Smaller upload zone (min-h-[300px])
- Accordion-style panels to save vertical space

**Tablet (md:):**
- Side-by-side option with horizontal scroll if needed
- Standard padding restored

**Desktop (lg:+):**
- Full two-column layout
- Maximum readability for JSON data
- Fixed heights with internal scrolling

## Page Composition

**Single-Page Application Layout:**
1. **Header** (py-6): Title, subtitle, format support badges
2. **Upload Section** (conditional): Large drop zone when no data
3. **Data Panels** (conditional): Side-by-side transformed/original when data loaded
4. **Control Bar**: Actions (download, clear) with transformation stats
5. **Footer** (py-8): Minimal - format documentation link, timestamp conversion info

**No Hero Image Required** - This is a utility tool focused on functionality over marketing appeal.

## Accessibility & Usability
- Keyboard navigation for all actions (tab order: upload → download → clear)
- ARIA labels for drag-drop zones
- Screen reader announcements for format detection
- High contrast for code readability
- Focus indicators on all interactive elements (ring-2 ring-offset-2)

## Animation Guidelines
**Minimal Animations Only:**
- Panel fade-in on data load (duration-200)
- Success state pulse (one-time)
- No continuous animations
- Smooth transitions for state changes