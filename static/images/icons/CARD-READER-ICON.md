# Card Reader Icon (16x16)

## Overview
A 16x16 pixel icon designed for the btcrobot trading robot UI interface to represent card reader and data reading functionality.

## Design Details
- **Size**: 16x16 pixels
- **Style**: Simple and elegant, pixel-perfect design
- **Color Scheme**: Blue-based palette
  - Base blue: `#2d6cdf`
  - Highlight: `#639bff`
  - Shadow: `#1c47aa`
  - Accent: `#78aeff`
  - Chip detail: `#e8f2ff`, `#bcceff`
  - Data lines: `#acc8ff`

## Design Elements
1. **Card Shape**: Rounded rectangle representing a smart card or reader device
2. **Chip Area**: Light-colored chip section in the center-left
3. **Data Lines**: Horizontal lines on the right representing data transmission
4. **Signal Indicator**: Arrow/signal shape indicating active reading/transmission
5. **Indicator Slot**: Left-side accent line for visual balance

## Files Provided

### PNG Format (with transparent background)
- `png/card-reader.png` - Standard 16x16 PNG
- `png/card-reader-16.png` - Same file with explicit size in filename

### SVG Format (scalable vector)
- `svg/card-reader.svg` - Vector format for future modifications

## Usage Examples

### HTML
```html
<img src="/static/images/icons/png/card-reader.png" alt="Card Reader" width="16" height="16">
```

### As Favicon or UI Element
```html
<link rel="icon" type="image/png" sizes="16x16" href="/static/images/icons/png/card-reader-16.png">
```

### In Navigation or Buttons
The icon works well in:
- Navigation menus
- Button icons
- Status indicators
- Dashboard elements
- Data reading/trading interfaces

## Technical Specifications
- **PNG**: 151 bytes, 32-bit RGBA with alpha transparency
- **SVG**: 1.4KB, scalable vector graphics with CSS styling
- **Background**: Fully transparent
- **Compatibility**: Standard web formats, works in all modern browsers

## Modification Guide
To modify the icon:
1. Edit `svg/card-reader.svg` for vector changes
2. Adjust colors in the `<style>` section of the SVG
3. For PNG modifications, regenerate from the Python script or use the SVG as source
4. Maintain 16x16 pixel dimensions for consistency with existing icon set

## Color Palette Reference
```css
.card-base { fill: #2d6cdf; }      /* Main card body */
.card-highlight { fill: #639bff; }  /* Top highlight band */
.card-shadow { fill: #1c47aa; }     /* Bottom shadow */
.accent { fill: #78aeff; }          /* Indicator slot & signal */
.card-chip { fill: #e8f2ff; }       /* Chip area light */
.chip-detail { fill: #bcceff; }     /* Chip detail lines */
.data-line { fill: #acc8ff; }       /* Data transmission lines */
```

---

**Created**: 2024-11-14  
**Purpose**: btcrobot trading bot UI enhancement  
**Location**: `/static/images/icons/`
