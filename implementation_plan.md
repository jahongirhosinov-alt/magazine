# 2D Minecraft Clone with Shop

We will build a 2D web-based Minecraft clone using HTML, CSS, and Vanilla JavaScript. Since the current workspace contains a Car Booking landing page (`202.html`), we will create new files specifically for this game to avoid overwriting your existing work.

## User Review Required

- **Scope:** We will build a 2D side-scrolling (terraria-style) grid where you can mine and place blocks. 
- **Shop System:** Mining blocks will give you "coins". You can open a Shop menu to buy new block types (like Wood, Brick, Diamond) using your coins, which you can then place in the world.

## Open Questions

1. **New Files:** I plan to create `minecraft.html`, `minecraft.css`, and `minecraft.js` in your current folder (`Desktop/202/`). Is that okay, or do you want me to overwrite the existing `202.*` files?
2. **Graphics:** We will use simple colored squares/CSS to represent blocks to keep it fast and responsive. Is that acceptable for the first version?

## Proposed Changes

### Game Engine & UI

#### [NEW] c:\Users\IT-PARK\OneDrive\Desktop\202\minecraft.html
Will contain the main game canvas/grid container, the UI for the player's inventory, coin balance, and a modal/sidebar for the Shop.

#### [NEW] c:\Users\IT-PARK\OneDrive\Desktop\202\minecraft.css
Will handle the styling of the grid, blocks, shop UI, and ensure a responsive and aesthetically pleasing design.

#### [NEW] c:\Users\IT-PARK\OneDrive\Desktop\202\minecraft.js
Will handle the core game logic:
- **World Generation:** Generating a grid with sky, grass, dirt, and stone layers.
- **Interaction:** Clicking on blocks to mine them (adds coins). Clicking on empty sky to place the currently selected block.
- **Shop System:** Purchasing blocks with coins to unlock them in the inventory.

## Verification Plan

### Manual Verification
- Open `minecraft.html` in the browser.
- Verify that clicking on blocks removes them and increases the coin count.
- Verify that clicking the "Shop" button opens a menu where items can be purchased.
- Verify that purchased items can be selected and placed in the world.
