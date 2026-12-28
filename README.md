# Fusion Lab Defense

A browser tower-defense game for KSSM Form 4 Chemistry (DLP), Chapter 2: Matter and the Atomic Structure.

**Play:** https://aimankahruddin.github.io/fusion-lab-defense/

- Four levels (2.1 to 2.4), a tutorial, a sandbox, an almanac and quizzes
- Relaxed, Normal and Expert difficulty
- English and Bahasa Melayu: switch on the title screen or with the EN/BM button during a run
- Every unit, invader, cart and shot is a real 3D model on a perspective board, with cast shadows and reflections. The flat art stays as the fallback when 3D is off
- A 3D rooftop city with day and night, rain, puddle reflections and searchlights, drawn with hand-written WebGL 2. The **3D city** setting on the title screen changes its quality or turns it off
- A caped hero whose armor follows the last element placed: tap an invader or press H to strike
- Online co-op for up to 4 players: choose **Play with friends**, create a room and send the invite link

The whole game is `index.html`. It has no libraries and no build step, and solo play works offline. Co-op connects the players' browsers directly and uses the public PeerJS server only to introduce them. Progress is saved in each player's own browser.

The embedded Fredoka font is under the SIL Open Font License 1.1.
