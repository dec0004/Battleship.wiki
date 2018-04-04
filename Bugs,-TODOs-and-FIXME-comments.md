These were the bugs, TODOs or FIXME comments found in the code base:

## GameResources

**Line 185:** "' SwinGame.DrawBitmapPart(_LoaderFull, 0, 0, fullW, 66, BG_X, BG_Y)" - Line was commented out

**Line 192:** "' SwinGame.DrawTextLines(message, Color.White, Color.Transparent, _LoadingFont, FontAlignment.AlignCenter, TX, TY, TW, TH)" - Line was commented out

&nbsp;

## MenuController

**Line 115 - DrawMainMenu function:** "'Clears the Screen to Black" - This comment inside the function refers to non-existent or commented-out code.

**Line 116 - DrawMainMenu function:** "'SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50)" - Line of code is commented out.

**Line 126 - DrawGameMenu function:** "'Clears the Screen to Black" - This comment inside the function refers to non-existent or commented-out code.

**Line 127 - DrawGameMenu function:** "'SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50)" - Line of code is commented out

**Line 139 - DrawSettings function:** "'Clears the Screen to Black"  - Refers to non-existent or commented-out code.

**Line 140 - DrawSettings function:** "'SwinGame.DrawText("Settings", Color.White, GameFont("ArialLarge"), 50, 50)" - Line of code is commented out

**Line 175 - DrawButtons function:** "'SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT)' - Line of code is commented out

&nbsp;

## GameController

**Line 84 - StartGame function:** "'AddHandler _human.PlayerGrid.Changed, AddressOf GridChanged" - Line of code is commented out.

**Line 96 - EndGame function:** "'RemoveHandler _human.PlayerGrid.Changed, AddressOf GridChanged" - Line of code is commented out

&nbsp;

## DeploymentController

**Line 118 - DrawDeployment function:** "'SwinGame.DrawText("U/D", Color.Gray, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)" - Line of code is commented out

**Line 119 - DrawDeployment function:** "'SwinGame.DrawText("L/R", Color.White, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)" - Line of code is commented out

**Line 122 - DrawDeployment function:** "'SwinGame.DrawText("U/D", Color.White, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)" - Line of code is commented out

**Line 123 - DrawDeployment function:** "'SwinGame.DrawText("L/R", Color.Gray, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)" - Line of code is commented out

**Lines 133-135 - DrawDepoyment function:** If-else statement is commented out, replaced with another line of code

**Line 146 - DrawDeployment function:** "'SwinGame.FillRectangle(Color.LightBlue, PLAY_BUTTON_LEFT, PLAY_BUTTON_TOP, PLAY_BUTTON_WIDTH, PLAY_BUTTON_HEIGHT)" - Line of code is commented out

**Line 147 - DrawDeployment function:** "'SwinGame.DrawText("PLAY", Color.Black, GameFont("Courier"), PLAY_BUTTON_LEFT + TEXT_OFFSET, PLAY_BUTTON_TOP)" - Line of code is commented out


&nbsp;

By Huseyin Erozkan