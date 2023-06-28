In an early stage of the game, I've implemented player movement where you steer a small space craft using the arrow keys. There was a bug in the movement code. I decided to turn to AI to see whether it could detect what was wrong.

![image](https://github.com/hsjunnesson/space_hell/assets/68118/ef41cb69-149f-4c25-95dc-3aaca0952afd)

When your space ship was still, and you held down one arrow key to move it - it would take a split second before it started moving. When you held down two arrow keys, to move diagonally, it started moving instantly. I asked Cody about this - Cody is an integration in Visual Studio Code that is part of an application called SourceGraph https://about.sourcegraph.com/cody