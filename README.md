# ujjwal6792/homebrew-tap

```sh
brew tap ujjwal6792/tap
brew trust --tap ujjwal6792/tap   # Homebrew requires trusting third-party taps
```

| Package | Install | Source |
| --- | --- | --- |
| AeroSpace (fork tracking upstream `main`) | `brew install --cask ujjwal6792/tap/aerospace` | [ujjwal6792/AeroSpace](https://github.com/ujjwal6792/AeroSpace) |
| pg-studio | `brew install ujjwal6792/tap/pg-studio` | [ujjwal6792/pg-studio](https://github.com/ujjwal6792/pg-studio) |

`Casks/aerospace.rb` and `Formula/pg-studio.rb` are generated and pushed by each project's release workflow; don't edit them by hand.
