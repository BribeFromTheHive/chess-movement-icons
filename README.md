# BoardSense Pieces

## [V4](v4) · Orbital queen

![V4 white and black pieces](v4/Preview.png)

The larger circles span half a square. Four intersecting orbits mark the queen, and eight fine spokes surround the king’s red center. The knight has two curved cells per arm with a tip for each landing direction. The inner symbols use 1.45-unit strokes on a 64-unit grid.

Static pawns include the double-step chevron and both diagonal arrows in either orientation. On the live BoardSense board the chevron follows double-step availability.

[SVG](v4/svg) · [PNG](v4/PNG) · [Flipped pawns](v4/flipped) · [Lichess user style](v4/BoardSense.user.css)

## [V3](v3) · Fully expanded

![White and black kings, queens, rooks, bishops, knights and pawns](v3/Preview.png)

V3.3 uses 0.5-unit outlines on a 64-unit grid, with 2-unit inner symbols. It uses short arrows for kings, pawns and knights. Longer arrows show the sliding moves of queens, rooks and bishops.

These static pieces show every movement direction regardless of the position. The knight’s slashed squares show the two steps it jumps over. Each triangular tip marks a landing direction. The queen has a hollow five-point star. The pawn shows a centered triangle and both diagonal captures. The double-step chevron appears only on live BoardSense pawns when the move is available.

[SVG](v3/svg) · [PNG](v3/PNG) · [Flipped pawns](v3/flipped) · [Lichess user style](v3/BoardSense.user.css)

## [V2](v2)

Version 2.2 uses uniform 1.6-unit outlines on a 64-unit grid. White pieces have black strokes and black pieces have white strokes.

![V2 kings, queens and complete set](v2/Preview.png)

The red target marks the king. The queen has an open ring, the rook a square and the bishop an X. The knight has an upright checkmark and four forked bones. The pawn’s triangle points forward and its spikes point toward captures.

[SVG](v2/svg) · [PNG](v2/PNG) · [Flipped pawns](v2/flipped) · [Lichess user style](v2/BoardSense.user.css)

Choose one stylesheet at a time. The orientation instructions below apply to all sets within their respective folders.

## Original · Old

![Both colors, king through pawn](Preview.png)

Movement-based chess symbols by BribeFromTheHive. The king is the target. The queen combines the rook’s straight rays and the bishop’s diagonals. The knight bends at the joint. Pawn tips point toward captures.

## Files
- svg/ contains 12 transparent vector pieces. File names use the side and piece, e.g. wN for the white knight.
- PNG/ contains matching 256 × 256 images.
- flipped/ contains replacement pawns for Black at the bottom.

## Orientation
Use svg/ when White is below. When Black is below, swap only wP and bP for the same names under flipped/. If the renderer already rotates the artwork, avoid a second rotation. Render full-square images without padding for the sliding pieces.

## Lichess on the web
BoardSense.user.css is an experimental, self-contained stylesheet for the 2D Chessground board. It contains no executable script or remote image requests. It relies on the board’s orientation class and preserves the transforms used to position pieces.

On iPhone, enable Userscripts for Safari, place the CSS file in its selected scripts directory and allow access to lichess.org. Refresh a Lichess analysis board, then flip it to check the pawn tips face the opposing side. Disable the style to restore your usual set. The native Lichess app does not load Safari styles.

No public reuse license has been selected.
