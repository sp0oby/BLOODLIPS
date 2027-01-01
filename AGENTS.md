# Making a collection with BloodLips

BloodLips turns folders of PNG layers into an NFT collection: images, metadata, a rarity table and a provenance hash. The person you're helping has art, or is about to make some, and wants a finished collection.

## Before you start

1. If you'll change the code, load the language first: read `~/.blood/toolchains/*/share/skill/SKILL.md`. Blood is new, so don't guess its syntax. If Blood says version `0.0.30` isn't installed, run `blood toolchain install 0.0.30`. Making a collection only needs the config and the commands.
2. Read `README.md` and `bloodlips.toml`. They're short.
3. Ask for what you can't see: the name, how many, which traits should be rare, which should never meet, and whether there are one of ones.

## The steps

1. Put the layers in `layers/`, one folder each, all PNGs the same size. The weight goes in the file name: `Halo#5.png`.
2. Write `bloodlips.toml`: the collection, then a `[[layer]]` per folder, back to front.
3. `blood run -- check` shows how often each trait comes up. Show the person, and change the weights until they're happy.
4. `blood run -- preview` draws `preview.png`. Look at it yourself. Check that layers line up, nothing is hidden behind something else, and no pair of traits clashes. Use `[[forbid]]` for pairs that do.
5. `blood run -- build` draws everything into `build/`.
6. The person uploads `build/images` to IPFS and gives you the address. Then `blood run -- metadata ADDRESS`.
7. The person uploads `build/json`. That second address goes to the contract.
8. Once the art is revealed on chain, `build/gallery.json` can go into BloodMint. Not before: it says which piece is which.

[BloodMint](https://github.com/sp0oby/BLOODMINT) has the contract and the page, and its own `AGENTS.md`.

## Where things are

| | |
| --- | --- |
| Settings and their checks | `config.blood` |
| Who gets which traits | `deal.blood`, `rng.blood` |
| Drawing and blending | `blend.blood`, `studio.blood` |
| What goes in the JSON | `metadata.blood` |
| The commands | `main.blood` |

## Rules

- Never share or print the seed in public, and tell the person to keep it private until the mint is over. With the seed, the config and the art, anyone can work out which token gets what.
- After step 5, don't change a trait, a weight, a rule, the size or the seed without building again. `metadata` refuses if they don't match.
- Each `build` replaces the last. Copy `build/` somewhere safe before building again if the person might want it.
- Don't edit files in `build/` by hand. Change the config and run the command.
- Don't upload anything or run `cast` unless the person asks for exactly that.
- If you change how tokens are dealt, every existing collection changes too. The test "the random stream never changes" is there to stop that.

## Check your work

```sh
blood check
blood test
blood run -- check
blood run -- preview    # then look at preview.png
```
