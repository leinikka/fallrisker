# CLAUDE.md - Fallrisk-Identifieraren

## Project Overview

**Fallrisk-Identifieraren** (Fall Risk Identifier) is an educational web-based game designed to help users identify potential fall hazards in workplace environments. The game is entirely in Swedish and focuses on workplace safety training.

### Purpose
- Train users to recognize fall risks in various workplace scenarios
- Provide interactive feedback on hazard identification
- Score users based on accuracy and speed

### Technology Stack
- Pure HTML5, CSS3, and Vanilla JavaScript (ES6+)
- No frameworks or build tools required
- Client-side only (no backend)
- Responsive design for desktop and mobile

## Repository Structure

```
/home/user/fallrisker/
├── index.html              # Landing page with instructions
├── game.html               # Main game interface
├── facit.html              # Developer tool for hotspot calibration
├── css/
│   └── styles.css          # All styling (responsive, animations)
├── js/
│   ├── game.js             # Core game logic (FallRiskGame class)
│   └── facit.js            # Hotspot editor (AdvancedHotspotEditor class)
├── media/
│   ├── Workplace1.png      # Game image 1
│   ├── Workplace2.png      # Game image 2
│   ├── Workplace3.png      # Game image 3
│   └── logo.png            # Logo (currently not used in HTML)
└── .git/
```

## Key Components

### 1. Landing Page (index.html)
- **Purpose**: Welcome screen with game instructions
- **Features**:
  - Game title and description
  - Instructions list
  - "Starta spelet" (Start game) button linking to game.html
- **Dependencies**: css/styles.css

### 2. Game Interface (game.html)
- **Purpose**: Main interactive game experience
- **Features**:
  - Score display (starts at 0)
  - Timer (60 seconds)
  - Found risks counter (X/5 format)
  - Workplace image with clickable hotspots
  - Control buttons (Starta, Pausa, Återställ)
  - Real-time feedback messages
  - Game over modal with score and replay options
- **Dependencies**:
  - css/styles.css
  - js/game.js (FallRiskGame class)

### 3. Developer Tool (facit.html)
- **Purpose**: Visual hotspot editor for developers
- **Features**:
  - Displays all workplace images with green hotspot overlays
  - Shows exact coordinates and dimensions
  - Interactive drag-and-drop hotspot editing
  - Resize handles on each hotspot
  - Live coordinate updates
  - "Generera & Spara Kod" button to download updated game.js
- **Dependencies**:
  - css/styles.css
  - js/game.js (for hotspot data)
  - js/facit.js (AdvancedHotspotEditor class)
- **Usage**: Development only - not for end users

## Architecture & Code Patterns

### FallRiskGame Class (js/game.js)

**Responsibility**: Core game logic and state management

**Key Properties**:
```javascript
- score: number              // Current player score
- timeLeft: number          // Remaining time in seconds
- foundRisks: number        // Number of hazards found
- totalRisks: 5             // Total hazards per image
- gameRunning: boolean      // Game active state
- gamePaused: boolean       // Pause state
- currentImage: string      // Path to current workplace image
- foundHotspots: Set        // Tracks already-found hotspots
- workplaceImages: Array    // Paths to all workplace images
- hotspots: Object          // Hotspot definitions (percentage-based)
```

**Hotspot Data Structure**:
```javascript
this.hotspots = {
  'media/Workplace1.png': [
    {
      x: 13.8,                    // Left position (%)
      y: 75.5,                    // Top position (%)
      width: 19.9,                // Width (%)
      height: 11.7,               // Height (%)
      name: 'Förlängningskabel på golv'  // Swedish name
    },
    // ... 4 more hotspots per image
  ],
  // ... 2 more workplace images
}
```

**Important**: All coordinates are percentage-based for responsive scaling.

**Key Methods**:
- `initializeGame()` - Sets up DOM references and event listeners
- `startGame()` - Starts or resumes game, loads random image
- `pauseGame()` - Pauses timer and gameplay
- `resetGame()` - Resets all state to initial values
- `handleImageClick(event)` - Main click detection logic with coordinate conversion
- `markHotspot(hotspot, containerRect)` - Visual feedback for found hazards
- `endGame(message)` - Stops game and shows modal

**Coordinate System**:
The game uses a sophisticated coordinate system to handle responsive images:
1. Click coordinates are captured in screen pixels
2. Converted to percentage relative to displayed image dimensions
3. Accounts for `object-fit: contain` with aspect ratio calculations
4. Handles letterboxing/pillarboxing offsets
5. Compares against percentage-based hotspot definitions

### AdvancedHotspotEditor Class (js/facit.js)

**Responsibility**: Developer tool for calibrating hotspot positions

**Key Features**:
- Drag-to-move hotspots
- Corner handles for resizing
- Real-time coordinate display
- Visual feedback (color changes on interaction)
- Code generation and file download

**Interaction States**:
- `isDragging` - Hotspot being moved
- `isResizing` - Hotspot being resized
- `activeElement` - Currently manipulated element
- `activeHandle` - Active resize handle (nw, ne, sw, se)

**Output**: Generates complete game.js file with updated coordinates

### Styling Architecture (css/styles.css)

**Design System**:
- **Colors**:
  - Primary gradient: `#667eea` to `#764ba2` (purple gradient)
  - Success: `#27ae60` / `#2ecc71` (green)
  - Danger: `#e74c3c` / `#c0392b` (red)
  - Info: `#3498db` (blue)
  - Dark text: `#2c3e50` / `#34495e`
- **Effects**:
  - Glassmorphism: `backdrop-filter: blur(10px)` with transparent white backgrounds
  - Shadows: Multiple levels (`0 2px 10px` to `0 20px 60px`)
  - Animations: `pulse`, `modalSlideIn`
  - Gradients: `linear-gradient(45deg, ...)` for buttons
- **Layout**:
  - Flexbox for component layouts
  - CSS Grid for coordinate displays
  - Responsive breakpoints: 768px, 480px
  - Mobile-first considerations

**Key Classes**:
- `.main-container` - Centered content wrapper
- `.game-area` - Image display area with relative positioning
- `.hotspot-marker` - Visual indicator for found hazards
- `.modal` - Game over overlay
- `.editable-hotspot` - Facit editor hotspot overlay
- `.coordinates-panel` - Live coordinate display

## Development Workflows

### Making Changes to the Game

#### Modifying Game Logic
1. Edit `js/game.js`
2. Test in browser by opening `game.html`
3. Check browser console for errors
4. No build step required - just refresh

#### Adjusting Hotspot Positions
1. Open `facit.html` in browser
2. Visually see all hotspots on all workplace images
3. Drag hotspots to move them
4. Drag corner handles to resize
5. Watch coordinates update in real-time
6. Click "💾 Generera & Spara Kod" button
7. Download the new `game.js` file
8. Replace the existing `js/game.js` with the downloaded version
9. Test in `game.html` to verify changes

**CRITICAL**: The facit.js editor generates a COMPLETE game.js file. If you manually edit game.js, those changes will be overwritten if you later use the hotspot editor.

#### Adding New Workplace Images
1. Add image to `media/` directory (e.g., `Workplace4.png`)
2. Update `workplaceImages` array in `js/game.js`:
   ```javascript
   this.workplaceImages = [
       'media/Workplace1.png',
       'media/Workplace2.png',
       'media/Workplace3.png',
       'media/Workplace4.png'  // New image
   ];
   ```
3. Add hotspot definitions in `this.hotspots`:
   ```javascript
   'media/Workplace4.png': [
       { x: 10, y: 20, width: 15, height: 10, name: 'Hazard name' },
       // ... add 4 more (total 5 per image)
   ]
   ```
4. Update `facit.js` with same changes to `workplaceImages` and `defaultHotspots`
5. Test both game.html and facit.html

#### Modifying Styling
1. Edit `css/styles.css`
2. Refresh browser to see changes
3. Check responsive breakpoints at 768px and 480px widths

### Testing Checklist

Before committing changes:
- [ ] Test game start/pause/reset functionality
- [ ] Verify all 3 workplace images load correctly
- [ ] Click on each hotspot to ensure detection works
- [ ] Verify scoring (+100 for correct, -10 for incorrect)
- [ ] Test timer countdown and game over at 0 seconds
- [ ] Test "found all 5 risks" end condition
- [ ] Verify modal appears correctly
- [ ] Test on mobile viewport (responsive design)
- [ ] Check facit.html shows all hotspots correctly
- [ ] Verify console has no errors

## Important Conventions & Guidelines

### For AI Assistants

#### Language
- **Swedish**: All user-facing text MUST be in Swedish
- **Code**: Comments and variable names can be in English, but prefer Swedish for consistency
- **Hotspot names**: Always in Swedish (e.g., "Förlängningskabel på golv")

#### Coordinate System Rules
1. **Always use percentages** for hotspot positions (never pixels)
2. **Round to 1 decimal place** (e.g., 13.8, not 13.83472)
3. **Valid ranges**:
   - x: 0-100 (but typically 0-95 to ensure hotspot fits)
   - y: 0-100 (but typically 0-95 to ensure hotspot fits)
   - width: 3-50 (minimum 3% for visibility)
   - height: 2-50 (minimum 2% for visibility)
4. **Coordinate origin**: Top-left corner (0, 0)

#### Game Balance
- **Total risks per image**: Always 5 (hardcoded in multiple places)
- **Timer**: 60 seconds default
- **Scoring**:
  - Correct click: +100 points
  - Incorrect click: -10 points (minimum 0)
- **Hotspot sizes**: Should be generous enough to be clickable but not overlap

#### Code Style
- **Classes**: Use ES6 class syntax
- **Event handlers**: Arrow functions for lexical `this` binding
- **DOM manipulation**: Cache element references in constructor
- **State management**: All state in class properties
- **No dependencies**: Keep the project vanilla JS (no npm, no frameworks)

#### File Modifications
- **NEVER** add build tools (webpack, vite, etc.)
- **NEVER** introduce dependencies (React, Vue, jQuery, etc.)
- **PRESERVE** the simple structure (HTML, CSS, JS files)
- **MAINTAIN** backward compatibility with existing browsers

#### Hotspot Editor Special Notes
- The `facit.js` generates code dynamically
- Template literal in `generateAndDownloadCode()` creates entire game.js
- When editing game logic, you must update BOTH:
  1. The actual game.js file
  2. The template in facit.js (lines 766-999)
- Otherwise, using the hotspot editor will overwrite manual changes

### Responsive Design Considerations
- Images use `object-fit: contain` - maintain aspect ratio
- Hotspots must scale with image using percentage coordinates
- Test at desktop (1920px), tablet (768px), mobile (480px)
- Touch targets should be minimum 44x44px on mobile

### Performance
- No lazy loading needed (only 3 images)
- Images should be optimized (PNG, reasonable file size)
- No animations during gameplay (only on markers)
- Timer uses setInterval (acceptable for 60s game)

## Common Tasks

### Task: Change Timer Duration
**File**: `js/game.js` (and template in `facit.js`)
**Lines**: 6, 105, 770
```javascript
// Change from 60 to desired seconds
this.timeLeft = 60;  // Line 6 in constructor
// Also update in resetGame() line 105
// Also update in facit.js template line 770
```

### Task: Change Points Awarded
**File**: `js/game.js`
**Correct click** (line 210):
```javascript
this.score += 100;  // Change 100 to desired value
```
**Incorrect click** (line 224):
```javascript
this.score = Math.max(0, this.score - 10);  // Change 10 to desired penalty
```

### Task: Add Sound Effects
1. Add audio files to `media/` directory
2. In `game.js` constructor, create Audio objects:
   ```javascript
   this.successSound = new Audio('media/success.mp3');
   this.failSound = new Audio('media/fail.mp3');
   ```
3. Play in `handleImageClick()`:
   ```javascript
   if (hitHotspot) {
       this.successSound.play();
   } else {
       this.failSound.play();
   }
   ```

### Task: Translate to Another Language
1. Search for all Swedish text in HTML files
2. Replace with target language
3. Update hotspot names in `js/game.js`
4. Update CSS if text length changes significantly
5. Update all feedback messages in game.js

### Task: Add Difficulty Levels
1. Add difficulty selector to `index.html`
2. Pass difficulty to game via URL parameter or localStorage
3. In `game.js`, adjust based on difficulty:
   - Easy: 90 seconds, +150 points, -5 points
   - Medium: 60 seconds, +100 points, -10 points
   - Hard: 30 seconds, +50 points, -20 points

## Technical Details

### Browser Compatibility
- **Minimum**: Modern browsers with ES6 support
- **Required features**:
  - ES6 Classes
  - Template literals
  - Arrow functions
  - Set data structure
  - getBoundingClientRect()
  - CSS backdrop-filter (graceful degradation okay)
  - CSS Grid and Flexbox

### Image Requirements
- **Format**: PNG (transparent backgrounds okay)
- **Size**: Recommended max 2000px wide
- **Aspect ratio**: Any (handled by object-fit: contain)
- **Workplace images**: Should clearly show hazards
- **File naming**: WorkplaceN.png (where N is number)

### Known Limitations
1. **No persistence**: Scores not saved between sessions
2. **No leaderboard**: Single-player only, no score comparison
3. **Random image selection**: Can repeat same image on replay
4. **No mobile touch optimization**: Click works but no gestures
5. **Hotspot editor requires download**: Can't save directly to filesystem

### Future Enhancement Opportunities
- LocalStorage for high scores
- Multiple difficulty levels
- Progress tracking across sessions
- More workplace scenarios (offices, warehouses, etc.)
- Hints system for learning mode
- Explanation text for each hazard after game ends
- Share score functionality
- Print certificate on completion

## Git Workflow

### Branch Strategy
- Development happens on feature branches with prefix `claude/`
- Branch naming: `claude/claude-md-<session-id>`
- Main branch: Typically `main` or `master`

### Committing Changes
When making changes:
1. Test thoroughly using checklist above
2. Stage changes: `git add <files>`
3. Commit with descriptive message in English
4. Push to designated branch with: `git push -u origin <branch-name>`

### Example Commit Messages
- `Add CLAUDE.md documentation`
- `Update hotspot coordinates for Workplace2`
- `Fix timer bug when pausing game`
- `Improve mobile responsive layout`
- `Add sound effects for user feedback`

## Debugging Tips

### Common Issues

**Hotspots not detecting clicks**:
- Check browser console for coordinate calculation errors
- Verify hotspot definitions have correct percentage values
- Test in facit.html to see visual hotspot positions
- Ensure image fully loaded before clicking

**Images not loading**:
- Check file paths are relative to HTML file
- Verify media files exist in correct location
- Check browser console for 404 errors
- Test with browser dev tools network tab

**Styling issues**:
- Clear browser cache
- Check CSS file is linked correctly
- Verify no CSS syntax errors (missing semicolons, braces)
- Test in different browsers

**Timer not working**:
- Check console for JavaScript errors
- Verify `startTimer()` is called when game starts
- Ensure `stopTimer()` clears the interval properly

### Browser Console Commands
Useful for debugging:
```javascript
// Check current game state
window.fallRiskGame

// Manually set score
window.fallRiskGame.score = 500

// Add time
window.fallRiskGame.timeLeft = 120

// Log current image
console.log(window.fallRiskGame.currentImage)

// Check hotspot data
console.log(window.fallRiskGame.hotspots)
```

## File-Specific Notes

### index.html (Lines: 37)
- Simple landing page
- Footer copyright year should be updated annually
- Instructions list can be expanded as needed
- No JavaScript required

### game.html (Lines: 63)
- Modal initially hidden with `display: none`
- Game scene uses relative positioning for hotspot overlays
- Nav button links back to index.html
- Scripts loaded at end of body for performance

### facit.html (Lines: 46)
- Development tool only
- Loads both game.js and facit.js
- Should not be linked from user-facing pages
- Generates files for download (browser security prevents direct file writing)

### css/styles.css (Lines: 565)
- Mobile-first approach with media queries
- Uses CSS custom properties would improve maintainability (future enhancement)
- Animation keyframes at lines 241-254, 286-295
- Important flags used sparingly for editor overrides

### js/game.js (Lines: 337)
- Global exposure via `window.FallRiskGame` for facit.js access
- Initialized on DOMContentLoaded event
- All game logic in single class (good for simple game)
- Hotspot data embedded directly (no external JSON)

### js/facit.js (Lines: 1036)
- Complex drag-and-drop implementation
- Resize handles calculated dynamically
- Code generation uses template literal with JSON.stringify
- Loads hotspots from game.js instance for consistency

---

## Quick Reference

**Start developing**: Just open `index.html` in browser, no setup needed
**Edit hotspots**: Open `facit.html`, drag/resize, download new game.js
**Test changes**: Refresh browser, check console
**Deploy**: Upload all files to web server, maintain directory structure

**Key files to edit**:
- Game logic: `js/game.js`
- Appearance: `css/styles.css`
- Content: `*.html` files
- Hotspots: Use `facit.html` editor tool

**Never edit**:
- Don't modify generated code in facit.js template without updating game.js too
- Don't change coordinate system from percentages to pixels
- Don't remove the 60-second timer without considering game balance

---

*This documentation is for AI assistants and developers. Keep it updated when making structural changes to the codebase.*
