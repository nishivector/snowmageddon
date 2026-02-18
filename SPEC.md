# Snowmageddon - NYC Spring Cleanup Game

## Project Overview
- **Type**: Browser-based 3D clicker game
- **Core Functionality**: Players clean up debris emerging from melting snow piles in NYC before time runs out
- **Target Users**: Casual gamers looking for quick, satisfying gameplay

## Visual & Rendering Specification

### Scene Setup
- **Camera**: Fixed perspective camera looking down at street level (45° angle)
- **Lighting**: 
  - Ambient light (soft white, intensity 0.6)
  - Directional light (warm sunlight, intensity 0.8, casting from upper-right)
  - Hemisphere light (sky blue to ground brown)
- **Environment**: Gradient sky transitioning from winter gray-blue to spring blue

### Materials & Effects
- **Snow**: White/light blue with slight transparency, soft edges
- **Buildings**: Low-poly style with flat colors (brick red, concrete gray, tan)
- **Items**: Bright, cartoonish colors with slight glow
- **Post-processing**: None (keep it lightweight)

### Color Palette
- **Winter sky**: `#6B8BA4` to `#A8C8E8`
- **Spring sky**: `#87CEEB` to `#E0F4FF`
- **Snow**: `#FFFFFF` to `#E8F4FC`
- **Buildings**: `#8B4513` (brick), `#808080` (concrete), `#D2B48C` (tan)
- **UI**: `#FF6B35` (orange), `#4ECDC4` (teal), `#FFE66D` (yellow)

### 3D Assets (All Procedural)
- **Street**: Flat gray plane with lane markings
- **Buildings**: Simple box geometries with windows
- **Snow piles**: Irregular hemisphere shapes scattered across street
- **Trash items**: Simple geometric shapes (bottles, cans, papers, poopemoji, keys, phones, wallets)

## Simulation Specification

### Snow Melting
- **Initial scale**: 1.0 for all snow piles
- **Melting rate**: Scale decreases by 0.001 per frame
- **Minimum scale**: 0.3 (snow never fully disappears)
- **Visual**: Slight color shift toward blue as it melts

### Item Spawning
- **Spawn rate**: New item every 1-2 seconds
- **Max items**: 12 on screen at once
- **Spawn location**: Random position within snow pile bounds
- **Rise animation**: Items slowly emerge from snow over 2 seconds
- **Despawn**: If not clicked within 8 seconds, item sinks back into snow

### Physics/Animation
- **Pop effect**: Scale from 1.0 → 1.5 → 0 over 300ms
- **Particle burst**: 15 particles explosion on clean
- **Combo flash**: UI pulses on combo

## Interaction Specification

### User Controls
- **Mouse click**: Click on emerging items to clean them

### Game Mechanics
- **Base score**: 10 points per item cleaned
- **Combo system**: 
  - Combo timer: 2 seconds between cleans
  - 2x combo: 20 points
  - 3x combo: 40 points  
  - 4x combo: 80 points
  - 5x+ combo: 100 points (max)
- **Timer**: 60 seconds per round
- **Game over**: Show final score, option to restart

### Audio (Optional - Web Audio API)
- **Pop sound**: Short synthetic "pop" on clean
- **Combo sound**: Rising pitch with combo level

## UI Specification

### HUD Elements
- **Score**: Top-left, large font
- **Timer**: Top-center, countdown display
- **Combo**: Below score, shows current combo multiplier
- **Items cleaned**: Top-right counter

### Screens
- **Start screen**: Title "SNOWMAGEDDON", "Click to Start", instructions
- **Game over**: Final score, high score (localStorage), "Play Again" button

### Typography
- **Font**: Bold, playful (system font fallback: Arial Black, sans-serif)
- **Style**: Drop shadow for readability

## Acceptance Criteria

1. ✅ Game loads without errors in modern browsers
2. ✅ Snow piles visibly melt over time
3. ✅ Items spawn and emerge from snow piles
4. ✅ Clicking items triggers pop animation and particle burst
5. ✅ Combo system works (resets after 2 seconds of no clicks)
6. ✅ Timer counts down from 60 and ends game at 0
7. ✅ Score displays and updates correctly
8. ✅ Start and game over screens function
9. ✅ Sky gradient visible (winter to spring feel)
10. ✅ Low-poly NYC street aesthetic achieved
