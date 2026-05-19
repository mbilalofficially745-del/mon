# Circular Objects Physics Simulator

A web-based physics simulation featuring circular objects that fall under gravity and collide with each other and the environment.

## Features

✨ **Physics Simulation**
- Gravity-based falling mechanics
- Elastic collisions between circles
- Boundary collision detection and response
- Realistic momentum and mass-based physics

🎨 **Visualization**
- Colorful circles with unique colors
- Real-time velocity vectors
- Collision point indicators
- Smooth animation at 60 FPS

🎮 **Interactive Controls**
- Click anywhere on canvas to add circles
- "Add Circle" button for random placement
- Toggle velocity vectors visualization
- Toggle collision points visualization
- Reset button to clear and restart

📊 **Real-time Statistics**
- Circle count display
- FPS counter

## How to Use

1. Open `index.html` in a web browser
2. Click the "Add Circle" button or click directly on the canvas to add new circles
3. Watch as circles fall under gravity and collide with each other
4. Use the checkboxes to show/hide velocity vectors and collision points
5. Click "Reset" to clear the simulation and start fresh

## Files

- `index.html` - Main HTML structure
- `style.css` - Styling and layout
- `physics.js` - Physics engine with collision detection
- `app.js` - Main application logic and event handling

## Technical Details

### Physics Implementation

- **Gravity**: Constant downward acceleration (0.5 units/frame²)
- **Damping**: Energy loss on wall collisions (0.85 coefficient)
- **Friction**: Air friction (0.99 coefficient per frame)
- **Elasticity**: Bouncy collisions (0.9 coefficient)
- **Collision Detection**: Distance-based circular collision
- **Collision Resolution**: Impulse-based elastic collision response

### Performance

- Optimized collision detection (O(n²) between n circles)
- Efficient canvas rendering
- Smooth 60 FPS animation using RequestAnimationFrame

## Browser Support

- Chrome/Edge: Full support
- Firefox: Full support
- Safari: Full support
- Mobile browsers: Fully responsive

## License

MIT
