<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg">
  <img alt="" src="docs/logo.svg" width="260">
</picture>

<img alt="BloodLips" src="docs/bloodlips.svg" width="440">

**HashLips, but in [Blood](https://github.com/anomalyco/blood). Layered PNGs in, NFT collection out.**

[Quick start](#quick-start) · [Use your own art](#use-your-own-art) · [Rules](#rules) · [Launch](#launch) · [Coming from HashLips](#coming-from-hashlips) · [Benchmarks](#benchmarks)

</div>

> [!WARNING]
> **BloodLips is early (`0.5.0`) and will change, with no backward compatibility before `1.0`.**
> It targets Blood `0.0.30`, which is pre-alpha.

Put your layers in folders, set the odds, and get a finished collection: images, ERC-721 metadata, a rarity table and a provenance hash. The same art, config and seed always deal the same collection.

![Six layers, and the piece they make together](docs/layers.png)

Every combination comes out different. These are the first 18 of O Positive, the sample collection. Its layers are drawn in Blood too, in [`sample/`](sample/draw.blood).

![18 blood bags from the sample collection](docs/sample.png)

## What's inside

- **HashLips-style layers.** One folder per layer, one PNG per trait, and the weight in the file name: `Halo#5.png`.
- **Trait rules.** Keep two traits apart, set exact counts and reserve one of ones.
- **Blending.** Normal, multiply, screen and overlay, with opacity per layer.
- **Instant contact sheet.** See up to 400 tokens in one image before you draw the full set.
- **Provenance anyone can check.** Every image is hashed, and `sha256sum` is all it takes to verify.
- **Errors you can act on.** Misspell a trait and it lists the ones that exist.
- **Everything marketplaces read.** Traits, numbers, video or 3D, background color, and a file for the collection itself.
- **Uploads to IPFS.** One command for your own node, Pinata or Filebase. It works out the address first, then checks that the service got exactly your files.
- **Offline until you upload.** Nothing else touches the network, and nothing here touches a wallet or a private key.

## The kit

| | |
| --- | --- |
| **BloodLips** (this one) | Turns your layers into the collection: images, metadata, rarity |
| [BloodMint](https://github.com/sp0oby/BLOODMINT) | The contract, and the page people mint from |
| [Blood3](https://github.com/sp0oby/BLOOD3) | The library underneath, for building any other page that talks to a chain |

Start here if you have art to generate. When the collection is drawn, [Launch](#launch) takes you to a live mint.

You also need an IPFS node or service for the art, `curl` to upload it, a browser wallet, and any static web host.

## Quick start

1. Install Clang, then Blood `0.0.30`:

   | You're on | First |
   | --- | --- |
   | Ubuntu 24.04 or newer | `sudo apt install clang` |
   | Mac with Apple silicon, macOS 15 or newer | `xcode-select --install` |
   | Windows | Blood's own Windows version is experimental. Install Ubuntu with `wsl --install`, then follow the Ubuntu line inside it |

   ```sh
   curl -fsSL https://blood-lang.org/install.sh | sh
   export PATH="$HOME/.blood/bin:$PATH"
   ```

   If you get a newer Blood than `0.0.30`, that's fine. This repo asks for `0.0.30`, and Blood offers to download it. Say yes, or run `blood toolchain install 0.0.30`.

2. Fork this repo, clone your fork, and draw the sample collection:

   ```sh
   git clone https://github.com/YOUR_NAME/BLOODLIPS
   cd BLOODLIPS
   blood run -- preview    # draw a contact sheet: preview.png
   blood run -- build      # draw everything into build/
   ```

The first run takes longer because it compiles.

| Output | |
| --- | --- |
| `build/images/1.png` | The art |
| `build/json/1.json` | ERC-721 metadata, one file per token |
| `build/json/_metadata.json` | All the metadata in one file |
| `build/json/collection.json` | Your collection's name, picture and links, for marketplaces |
| `build/rarity.csv` | How often each trait came up |
| `build/hashes.txt` | SHA-256 of every image |
| `build/provenance.txt` | SHA-256 of `hashes.txt` |

Each `build` replaces the last one, so copy `build/` somewhere safe if you want to keep it.

## Use your own art

1. Replace the folders in `layers/`. Every PNG must be the same size.
2. Put the weight in each file name. Without a number, the weight is 1. For "nothing here", add an empty PNG such as `None#50.png`.
3. List the layers in [`bloodlips.toml`](bloodlips.toml), back to front.
4. Run `blood run -- check` to see how the traits fall without drawing anything.

```toml
name = "My Collection"
size = 10000
seed = "anything you like"

[[layer]]
folder = "Background"

[[layer]]
folder = "Shadow"
blend = "multiply"
opacity = 60
```

<details>
<summary><b>Every setting</b></summary>

| Collection | Default | |
| --- | --- | --- |
| `name`, `size`, `seed` | required | Tokens are named `name #id` |
| `description`, `external_url` | empty | Copied to every token |
| `start_id` | `1` | |
| `image_base` | `ipfs://REPLACE_ME` | Goes before `/1.png` in the metadata. `blood run -- metadata ADDRESS` sets it for you |
| `layers_dir` | `layers` | |
| `background_color` | empty | Six hex digits, such as `"ffffff"` |
| `animation` | empty | A video, sound or 3D model per token: `"ipfs://CID/{id}.mp4"`. You make and upload the files |

| `[[layer]]` | Default | |
| --- | --- | --- |
| `folder` | required | |
| `trait` | the folder name | The trait type shown on marketplaces |
| `blend` | `"normal"` | Or `"multiply"`, `"screen"`, `"overlay"` |
| `opacity` | `100` | Percent |
| `unique` | `true` | With `false`, tokens that differ only in this layer count as duplicates |

</details>

### With an agent

Put your layers in `layers/`, open the repo in your coding agent, and paste this. Fill in the brackets first:

```text
Read AGENTS.md, then set up my collection. My layers are in layers/, back to front: [folder, folder, ...].

Name: [name]
What it is: [one or two sentences]
How many: [1000]
Rare: [traits that should be rare]
Never together: [traits that clash]

Show me the trait odds and the preview before you build the full set.
```

## More for marketplaces

```toml
[[stat]]                    # a number every token rolls for itself
name = "Ink"
from = 1
to = 100
display = "number"          # or "boost_number", "boost_percentage", "date"

[collection]                # the collection's own page
image = "art/logo.png"      # without one, it uses your first token
banner = "art/banner.png"
```

Stats come from the seed but don't change who gets which traits. The collection's pictures are copied into `build/images`, so they go up with the rest. A one of one can have its own `animation`.

Marketplaces like big images. OpenSea suggests at least 3000 x 3000 pixels.

## Rules

Name traits as `Layer/Name`, without the weight.

```toml
[[forbid]]                  # never on the same token
trait = "Back/Horns"
with = ["Extra/Crown", "Extra/Headphones"]

[[exact]]                   # exactly this many, whatever the weight says
trait = "Extra/Crown"
count = 3

[[one_of_one]]              # a finished PNG that takes one token
file = "one-of-ones/golden.png"
name = "Golden"
id = 8                      # optional: random without it
traits = { "Blood" = "Golden" }
```

Weights are odds, not quotas, so a 10% trait lands near 10%. Rules shift the odds too. Use `[[exact]]` where the number matters. If the rules can't all be met, BloodLips says what doesn't fit and stops before drawing.

## Launch

From a folder of art to a live mint:

1. **Draw it.** `blood run -- build`
2. **Upload it.** To your own IPFS node, or with a key from Pinata or Filebase in `PINATA_JWT` or `FILEBASE_TOKEN`:

   ```sh
   blood run -- upload --dry-run       # shows both addresses, uploads nothing
   blood run -- upload --to pinata     # or local, or filebase
   ```

   It uploads the images, writes their address into the metadata, uploads that too, and prints the address for your contract. Anyone who learns it sees the whole collection, so wait until you're ready to reveal. Details are in [docs/upload.md](docs/upload.md).

   By hand: upload `build/images`, run `blood run -- metadata ipfs://YOUR_IMAGES_CID`, then upload `build/json`.

3. **Tell your contract.** In [BloodMint](https://github.com/sp0oby/BLOODMINT), paste the address into the owner page and press "Reveal the art". Any other ERC-721 works if its `tokenURI` adds the token's number and `.json` to that address.
4. **Open the mint.** BloodMint is the page for it. After someone mints, it shows them the piece they got.
5. **Add the gallery.** Once the art is revealed, copy `build/gallery.json` into BloodMint. People can then filter the collection by trait and sort it by rarity. Not before the reveal: it says which piece is which.

   ![BloodMint's gallery, with a filter for each trait](docs/gallery.png)

If you change a trait or the seed after step 1, `upload` and `metadata` notice that the images no longer match, and stop.

### Prove nothing was swapped

Publish the hash in `provenance.txt` before the mint and `hashes.txt` after it. Then anyone can check that no image was swapped:

```sh
cd build
sha256sum -c hashes.txt
sha256sum hashes.txt
```

> [!IMPORTANT]
> Keep the seed and `gallery.json` private until the mint is over. With the seed, the config and the art, anyone can work out which token gets what. Stay on one Blood version until then too, because PNG bytes can change between versions.

## Coming from HashLips

| | HashLips | BloodLips |
| --- | --- | --- |
| Layers | `layers/Eyes/Red#5.png` | The same |
| Config | `src/config.js` | `bloodlips.toml` |
| Generate | `node index.js` | `blood run -- build` |
| Output | `build/images`, `build/json` | The same |
| Leave a layer out of uniqueness | `bypassDNA: true` | `unique = false` |

## Benchmarks

100 tokens at 1024 x 1024 from the included layers, on a 2-core Linux cloud machine:

| | Time |
| --- | --- |
| BloodLips, compiled with `--release` | 1 to 2.5 s |
| BloodLips, `blood run` | 6 s |
| HashLips 1.1.1 on Node 22 | 8 to 11 s |

BloodLips uses every core and HashLips uses one. HashLips ran with `canvas` 3, because the older version it asks for wouldn't install there. Run your own art before you quote a number.

For a big collection, compile it once and use that:

```sh
blood build --release -o bloodlips
./bloodlips build
```

## Test

```sh
blood test
```

The tests cover the rules, the seed, the blending math and the config errors.

## Credits

- **[Blood](https://github.com/anomalyco/blood)** by Anomaly (MIT). BloodLips depends on its `image` and `toml` packages.
- **[HashLips Art Engine](https://github.com/HashLips/hashlips_art_engine)**, for the folder and file name layout. No code is copied from it.
- The wordmark is drawn from [DM Sans](https://github.com/googlefonts/dm-fonts) (SIL Open Font License).

No code is copied from other Blood projects.

## Changelog

**0.5.0**

- `upload` puts the collection on your own IPFS node, Pinata or Filebase, and checks that every file arrived.
- A new sample collection, O Positive. `blood run sample.main` draws its layers, in Blood.
- Your collection deals exactly the same as before.

**0.4.1**

- `metadata` points to BloodMint's owner page instead of a `cast` command.

**0.4.0**

- `build/gallery.json` for BloodMint's gallery: every trait, who has what, and a rarity rank. Collections deal exactly the same as before.

**0.3.1**

- The repo now names the Blood version it needs, so a newer Blood still builds it.

**0.3.0**

- `[[stat]]` adds number traits, with every style OpenSea has.
- `animation` and `background_color`.
- `collection.json`, with an optional picture and banner from `[collection]`.
- Existing collections deal exactly the same as before.
- `AGENTS.md`, so a coding agent can set up your collection.

**0.2.0**

- `metadata` takes the address of your uploaded images and fills in the config and every file. It understands `ipfs://`, a bare CID, a gateway link or a web address.
- `build` and `metadata` tell you what to do next.

**0.1.0**

- First release: layers, weights, rules, blending, a contact sheet, a rarity table and a provenance hash.

## License

[MIT](LICENSE), including the sample layers. Not affiliated with HashLips or Anomaly.
