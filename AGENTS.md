# AI Agent Instructions for Arcade Game Development

You are helping build an arcade game using Phaser 3. Follow these instructions carefully.

## Your Goal

Create an engaging, fun arcade game in **game.js** using **Phaser 3** (v3.87.0) with complete creative freedom.

## 📝 Files You Can Edit

**Main files:**
- `game.js` - Your game code
- `metadata.json` - Game name and description
- `cover.png` - Game cover image (PNG format)

**You can also:**
- Add new files for assets (images, sounds, fonts, etc.)
- Create additional JavaScript modules if needed
- Add npm dependencies to package.json
- Organize your code structure as you prefer

## 🎨 What You Can Use

**No restrictions!** Build your game however you want:

- ✅ External assets (images, sounds, sprites, tilemaps, fonts)
- ✅ Modern JavaScript (ES6+, imports, async/await)
- ✅ npm packages and libraries
- ✅ Network calls (fetch, APIs, websockets)
- ✅ Any file size - no artificial limits
- ✅ Phaser's complete feature set
- ✅ Base64-encoded images (if you prefer)
- ✅ Procedurally generated graphics
- ✅ Web Audio API
- ✅ Canvas-based rendering and effects

## Development Workflow

1. **Edit game.js**: Write your game code
2. **Add assets**: Images, sounds, etc. in appropriate folders
3. **Update metadata.json**: Set `game_name` and `description`
4. **Create cover.png**: Design a PNG cover image for your game
5. **Test your game**: The user will run `pnpm dev` when ready to test

## Phaser 3 Resources

- **Quick start guide**: @docs/phaser-quick-start.md
- **API documentation**: For specific Phaser methods and examples, search within docs/phaser-api.md

## 💡 Development Tips

- Write clean, maintainable code
- Use meaningful variable and function names
- Organize assets in logical folders
- Comment complex game logic
- Test frequently during development
- Consider adding multiple levels or game modes
- Add sound effects and music for better experience
- Polish your UI and visual feedback

## Game Structure

Your game.js should follow this structure:

```javascript
const config = {
  type: Phaser.AUTO,
  width: 800,
  height: 600,
  physics: { /* optional */ },
  scene: {
    preload: preload,
    create: create,
    update: update
  }
};

const game = new Phaser.Game(config);

function preload() {
  // Load assets (base64 only)
}

function create() {
  // Initialize game objects
}

function update() {
  // Game loop logic
}
```

## Important Notes

- Phaser 3 (v3.87.0) is loaded via CDN in index.html
- Focus on gameplay, creativity, and polish
- Use Phaser's built-in features (sprites, physics, tweens, particles, etc.)
- Test frequently in the development server
- **Controls**: Design intuitive controls (keyboard, mouse, touch as needed)
- Consider multiple players or game modes
- Add visual polish with particles, animations, and effects

## Best Practices

1. **Start with a prototype**: Get basic gameplay working first
2. **Iterate and polish**: Add features incrementally
3. **Use Phaser features**: Leverage built-in physics, tweens, particles, and effects
4. **Quality assets**: Use high-quality images and sounds for better experience
5. **Test thoroughly**: Ensure smooth gameplay and no bugs
6. **Add juice**: Polish with animations, particles, screen shake, sound effects
7. **Let the user test**: The user will run `pnpm dev` when ready - focus on building

Good luck building an amazing arcade game with complete creative freedom!