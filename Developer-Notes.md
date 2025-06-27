# 🧠 Developer Notes

## File Structure

- `escape_the_monster.py` — Main game file
- `enemy.png`, `Running Man.png`, `coin.png`, `Mooshroom.png` — Image assets
- `womp-womp.mp3`, `game music.mp3`, `song2.mp3`, `Best Aura Moments.mp3` — Audio files
- `high_score.txt` — Stores the high score

---

## Game Design Tips

- The game uses tile-based movement (40x40 grid).
- Enemies move toward the player every few frames (based on level).
- Player image flips horizontally when moving left.
- Power-up disables enemy movement for 5 seconds.

---

## Sound Management

Use `pygame.mixer.music` to play background music and `pygame.mixer.Sound` for effects.

---

## Ideas for Future Improvements

- Add a settings screen for volume and difficulty
- Add animated sprites
- Add a multiplayer mode
- Create mobile-friendly controls