# Running it

run npm dev or npm build + start

# Bug explanation

### On Dekstop (no bug)

`onSquareClick` is never fired after `onPieceDrop`

### On Mobile (bug)

`onSquareClick` is fired after `onPieceDrop` if

- false is returned in `onPieceDrop` (invalid move)
- true is returned `onPieceDrop` but the move is not played (fen stays the same)

`onSquareClick` is not fired after `onPieceDrop` if it's a legal move that is played and no premove


# Videos

- videos/desktop.mp4 -> works as intended
- videos/mobile-bug -> mobile bug (done with chrome dev tools but same behavior with a mobile device)

