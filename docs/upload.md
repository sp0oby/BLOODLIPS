# Upload

One command puts a finished build on IPFS: the images, then the metadata with their address in it. It ends with the address to paste into BloodMint's owner page.

```sh
blood run -- build
blood run -- upload --dry-run          # both addresses, nothing goes online
blood run -- upload --to local         # your own IPFS node
blood run -- upload --to pinata        # key in PINATA_JWT
blood run -- upload --to filebase      # key in FILEBASE_TOKEN, paid plan
```

The dry run on a test collection, after `build`:

```text
Test Print: 100 images (3.5 MB) and 102 metadata files

  Images    ipfs://bafybeih5pizdaprtyawmuqeg2vdu6s2k72r54jc3eiuqrffy3sykie7fvu
  Metadata  ipfs://bafybeib6sojrexzyxblodpjiemkqtadhqsidw2tgtjual3udmmt3whwmsm/
```

| Setting | |
| --- | --- |
| `--to local`, `pinata`, `filebase` | Where to. Without it: the service whose key is set, or else your own node |
| `--dry-run` | Works out both addresses and stops. It needs no key and starts no other program |
| `--key-file FILE` | The key, from a file instead of the environment |
| `--node ADDRESS` | Your node, if it isn't at `http://127.0.0.1:5001`. It has to be on this computer |
| `--yes` | Doesn't ask. For scripts. Needs `--to` |
| `--again` | Uploads even what is already up |
| `--accept CID` | Uses an address that couldn't be checked |
| `--config FILE` | As everywhere else. `upload` has to come first |

It changes the same things `metadata` does: `image_base` in `bloodlips.toml`, and the files in `build/json`. It also keeps `build/upload.txt`, a list of what went where.

## What it checks

Before it uploads:

- The build is finished and still matches the config.
- Every image is the one in `hashes.txt`.
- `build/images` and `build/json` hold exactly the files the build makes. A link, a folder or an extra file stops it. Hidden files such as `.DS_Store` stay behind. Files are sent by name, so `gallery.json`, the config and the seed are never on the list.
- You typed `yes`, after a warning. Images are named after their tokens, so the images alone already show who gets what.

After each folder it compares the service's address with its own. An address is a hash of the files, so if they match, the service has read every byte. It then says one of these:

- **Exactly your files.** The address is the one shown before.
- **Exactly your files, cut up in another way.** The address differs, but your files give it under other known settings. The metadata gets the service's address.
- **Not an address your files give.** It stops before it changes any metadata. A file may be missing, or the service may use settings we don't know. Look at a few files at that address. If they're right, pass it with `--accept`.

A matching address proves what the service received. It doesn't prove that the service keeps it. For a local node, it also asks whether the folder is pinned.

## If it stops halfway

Run the same command again. A folder that is already up is skipped: a node is asked, and for a service it's in `build/upload.txt`. The entry belongs to the exact files, so a changed folder is sent again. If you delete a folder at the service, use `--again`.

A service gets three tries, after 5 and 30 seconds, and only when a try can help: a lost connection, "too busy" or a server error. A refused key or a full plan stops at once. The same files give the same address each time.

A folder goes up in one request. If the connection drops at 90%, that folder starts over.

## Where it can go

Checked in the official docs in January 2027.

| | Takes folders | Free plan | Used |
| --- | --- | --- | --- |
| Your own node | [Yes](https://docs.ipfs.tech/reference/kubo/rpc/) | It's yours | `POST /api/v0/add` |
| Pinata | [Yes](https://docs.pinata.cloud/api-reference/endpoint/ipfs/pin-file-to-ipfs.md) | [500 files, 1 GB](https://pinata.cloud/pricing) | `POST https://api.pinata.cloud/pinning/pinFileToIPFS` |
| Filebase | [Yes](https://filebase.com/docs/ipfs/rpc-api), on a paid plan | [No folders](https://filebase.com/pricing) | `POST https://rpc.filebase.io/api/v0/add` |

- **Pinata.** [25 GB at most per upload, and they advise 15 GB](https://docs.pinata.cloud/account-management/limits.md). Their price page doesn't say whether each file in a folder counts toward the 500, so assume it does. Their docs disagree on whether the newer `/v3/files` address takes a folder in one request. Both agree on `pinFileToIPFS`, and their own library still used it in version 2.8.0. For large folders they recommend their library, which sends one file at a time. The requests it makes aren't in their API docs, so this doesn't copy them.
- **Filebase.** The token belongs to one bucket. Copy it from the IPFS API tab on their access keys page. [Starter was $20 a month](https://filebase.com/pricing).
- **Your own node.** IPFS Desktop or `ipfs daemon`. The files are online only while it is. Pin both addresses on a service before you reveal.

Left out: [Infura](https://filecoin.io/blog/Infuras-IPFS-Service-is-Shutting-Down-August-15-2026) closed its IPFS service in August 2026. [Storacha](https://discuss.ipfs.tech/t/recovering-a-directory-cid-no-longer-served-files-referenced-on-chain-gateways-return-504-loadblockfailederror/20271), once web3.storage, closed in May 2026, according to the IPFS forum. [Lighthouse](https://docs.lighthouse.storage/how-to/upload-data/file) documents folders for its own library, but not the request behind it.

## Your key

- It comes from the environment or a file, never the command line. Other programs on a computer can read command lines. If you put one there by mistake, the error doesn't repeat it.
- A key file has to be outside the project and outside any git repo, and only you may read it (`chmod 600`).
- It goes to the service's own address, over https, and nowhere else. A redirect stops the upload.
- If a service repeats the key in an error, the error isn't shown.

**Why `curl`.** Blood has an https client, but its makers call the Blood crypto behind it unaudited and only for tests. The audited one is a C library that every build of BloodLips would then need. `curl` is on nearly every computer and gets security updates with the system. BloodLips starts it with three fixed arguments, `curl -q -K -`, and passes the rest, key included, through its input. `-q` ignores a `.curlrc`, which could turn on redirects or a log. If you put the key in an environment variable, `curl` inherits that too, like every program you start from that terminal.

## How the address is worked out

`cid.blood` does it in Blood. Pinata documents these settings for version 1 addresses, and a node gets the same ones:

- Files are cut into 256 KiB blocks. A file of one block is that block. Above that, blocks hang in a tree with 174 to a node, all at the same depth.
- A folder is one block with its names in byte order, until it gets big. IPFS adds up the bytes of every name and every CID (36 each). **Above** 262,144 the folder is split. At exactly 262,144 it isn't. With names like `1.json` that happens around 5,900 files.
- A split folder has 256 slots. A name goes in the slot given by the first byte of its MurmurHash3. Names that share a slot move down a level, to the next byte.

Services don't agree on the splitting rule. Kubo before 0.40 also split at exactly 262,144, and the newer `unixfs-v1-2025` settings count more bytes per file ([IPIP-499](https://specs.ipfs.tech/ipips/ipip-0499)). So the check afterwards tries every known setting both split and whole. Filebase and Pinata haven't published their splitting rule.

```blood
pub struct Cut { chunk: u64, width: u64, version: u64 }
pub const CLASSIC: Cut
pub fn file_link(bytes: [u8], cut: Cut) -> Link
pub fn folder_link(entries: Vec<Entry>, version: u64) -> Link fails { Problem }
pub fn flat_folder(entries: Vec<Entry>, version: u64) -> Link
pub fn sharded_folder(entries: Vec<Entry>, version: u64) -> Link fails { Problem }
pub fn cid_text(cid: [u8]) -> str
pub fn read_cid(s: str) -> Option<Vec<u8>>
```

```blood
let one = Entry { name: "1.json", link: file_link(std.bytes.of_str("{}"), CLASSIC) }
cid_text(folder_link([one], 1)?.cid)  // bafybeigi3ajcjl7ltzviuiefwdskqwt344p2hj7qah2b332jt4uaurnmcy
```

## What was tested

- **Addresses.** 45 folders against kubo 0.43.1 and 14 against `ipfs-unixfs-importer` 18.0.3, all equal. They cover sizes around every block and tree edge, empty files, odd names, old and new addresses, and 1 to 10,000 files, including folders of exactly 262,143, 262,144 and 262,145 bytes. `cid_tests.blood` keeps a set of them.
- **A real node.** Kubo 0.43.1, offline, with 100 and 10,000 tokens (302 MB in under 6 seconds). Also a node set to `unixfs-v1-2025`, where 5,500 files give another address, which was recognized.
- **A fake service** under Pinata's and Filebase's names, with a test certificate and addresses from real kubo. It gave other settings, a missing file, a made up address, a redirect, refused keys, the key in an error, errors halfway, two addresses, nonsense, an endless answer and dropped connections. A `.curlrc` that asked for redirects and a log was ignored.
- **The network claim.** Under `strace`, `check`, `preview`, `build` and `upload --dry-run` opened no socket and started no program.

**Not tested: the real Pinata and the real Filebase.** They can't be reached from where this was built. So these come from their docs alone: that they accept the requests as sent, which settings they use for big folders, how they word errors, how they count files against a plan, and how long they take to answer after 10,000 files. Try the test collection first. It's 100 images and 3.5 MB. Also not tested: macOS, WSL, and a node that is connected to other nodes.

## Known limits

- No resume inside a folder. See above.
- A picture for the collection must have a simple ending, such as `.png`.
- After 15 minutes without any movement, a try counts as failed. That includes waiting for the answer.
- Progress for a service is `curl`'s own bar. Without a terminal there is none.
- `image_base` ends up in `bloodlips.toml`. If you push that file to a public repo before the reveal, the images are public too. That was already so with `metadata`.
