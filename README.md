# Touch The Base - Base & Farcaster Mini Game

**A fun, fast-paced mini-game where you tap/click the Base logo when it enters the zone!**

## About

Touch The Base is an interactive mini-game inspired by classic tap/click games. The Base logo bounces around the game zone, and your goal is to touch/click it when it enters the red target zone. It's designed to integrate with Base blockchain and Farcaster social protocol.

## Features

✨ **Dynamic Gameplay**
- Moving Base logo that randomly bounces around
- Red target zone in the center of the screen
- Score increases when you touch the Base logo in the zone

🎮 **Multi-Platform Controls**
- **Keyboard**: Press SPACEBAR to touch the Base
- **Mouse/Touch**: Click the "TOUCH!" button or directly click the Base logo
- **Mobile**: Full touch screen support

📈 **Progression System**
- Level-based difficulty that increases gameplay speed
- Combo counter - track consecutive successful hits
- Score multiplier based on current level
- 60-second game duration

🎨 **Visual Design**
- Base blockchain colors (Blue #0052E1)
- Orange accent zone (#FF6B35)
- Responsive design for all screen sizes
- Smooth animations and transitions

## Quick Start

1. Open `index.html` in your web browser
2. Click "TOUCH!" button or press SPACEBAR when Base logo enters the red zone
3. Build your combo and increase your score!
4. Play for 60 seconds to maximize your score

## How to Play

**The Goal**: Tap the Base logo when it's inside the red target zone

**Scoring**:
- Base Touch: +10 points × current level
- Combo Bonus: Consecutive hits without missing
- Level Up: Reach 5 × level combo to advance to next level

**Difficulty Progression**:
- Each level increases the game speed
- Base logo moves more frequently at higher levels
- Game speeds up to keep you challenged

## Controls

| Action | Control |
|--------|----------|
| Touch Base | SPACEBAR or TOUCH! button or click Base logo |
| Mobile Tap | Any touch on screen |
| Start Game | Open index.html |
| Play Again | Click "Play Again" after game ends |

## Installation

### Option 1: Play Online (Easiest)
```bash
# Just open the HTML file in your browser
index.html
```

### Option 2: Local Clone
```bash
git clone https://github.com/MansourDch/touch-the-base.git
cd touch-the-base
# Open index.html in your browser
```

### Option 3: GitHub Pages Deployment
1. Enable GitHub Pages in repository settings
2. Select `main` branch as source
3. Game will be live at: `https://yourusername.github.io/touch-the-base/`

## Technology

- **HTML5**: Game structure
- **CSS3**: Styling and animations
- **Vanilla JavaScript**: Game logic (no dependencies!)
- **Lightweight**: Fast loading and smooth performance

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Files

```
touch-the-base/
├── index.html      # Complete game (HTML + CSS + JS)
└── README.md       # This file
```

## Game Mechanics

**Base Logo Movement**
- Moves to random position every 2000ms (decreases with level)
- Glows when inside target zone
- Clickable anywhere on the logo

**Target Zone**
- Fixed red circle at game center
- Detects Base logo proximity (75px radius)
- Visual indicator shows when Base is in range

**Scoring Formula**
- Base Touch: 10 × Level
- Combo increases by 1 each successful touch
- Miss penalty: Combo resets to 0
- Level increase: When combo reaches 5 × Level

## Future Enhancements

- [ ] Base blockchain integration for on-chain scores
- [ ] Farcaster social sharing
- [ ] Multiplayer mode
- [ ] Power-ups and special items
- [ ] Sound effects and music
- [ ] Difficulty settings
- [ ] Leaderboard system
- [ ] NFT badges for achievements
- [ ] Custom themes

## Contributing

Contributions welcome!
- Report bugs
- Suggest features
- Submit pull requests
- Improve documentation

## License

MIT License - Feel free to use in your projects!

## Credits

Inspired by tap/click game mechanics

Built with ❤️ for the Base and Farcaster communities

## Contact

- **GitHub**: [@MansourDch](https://github.com/MansourDch)
- **Twitter/X**: [@urabdelaziz](https://twitter.com/urabdelaziz)
- **Email**: urabdelaziz@gmail.com

---

**Ready to touch the Base? Play now! 🚀**
