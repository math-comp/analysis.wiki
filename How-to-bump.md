# How to bump versions

NB: a "bundle" can contain dependencies *and* reverse-depencies

Every time something changes in the packaging of MathComp or Rocq or any dependency,
one has to execute `updateNixToolBox` to preserve the working environment.

Every time one changes `.nix/config.nix` (e.g., to add or update a bundle),
one has to execute
```nix-shell --arg do-nothing true --run "updateNixToolBox & genNixActions"```
(see https://github.com/rocq-community/coq-nix-toolbox).

