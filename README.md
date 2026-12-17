# seedlab-12w

`seedlab-12w` is a native BIP39 12-word seed phrase generator with balance verification across Bitcoin, Ethereum, and EVM-compatible chains.

## Download

| OS | Package | Download |
| --- | --- | --- |
| Windows | zip | [Download](../../releases/latest/download/seedlab-12w-v2.0.0-win-x86_64.zip) |
| macOS | zip | [Download](../../releases/latest/download/seedlab-12w-v2.0.0_darwin_universal.zip) |
| Linux | tar.gz | [Download](../../releases/latest/download/seedlab-12w-v2.0.0_linux_amd64.tar.gz) |

Checksums for each archive are listed in [CHECKSUMS.md](CHECKSUMS.md).

## What's New

Release `v2.0.0` adds BIP49/BIP84 native SegWit derivation, Argon2id passphrase wrapping for AES-256-GCM encrypted output files, and resumable session checkpoints.

Unpack the archive and run `./seedlab-12w --help` to configure derivation paths (`--purpose 44,49,84`), worker threads, and output encryption:

```bash
tar -xzf seedlab-12w-v2.0.0_linux_amd64.tar.gz
./seedlab-12w --words 12 --purpose 84 --probe
```

| Linux | Windows | macOS |
| --- | --- | --- |
| <img src="screenshots/seedlab-work2-c94206.png" width="230" alt="seedlab-12w Linux"> | <img src="screenshots/seedlab-work1-e28082.jpg" width="250" alt="seedlab-12w Windows"> | <img src="screenshots/seedlab-work3-781ba8.jpg" width="240" alt="seedlab-12w macOS"> |

## Output

![seedlab-12w output preview](screenshots/seedlab-result1-42613b.png)

Confirmed non-zero balances are logged with mnemonic, derivation path, public address, and confirmed balance.

## Changelog

- **v2.0.0:** Added BIP84 SegWit derivation, Argon2id output encryption, and checkpoint resume.
- **v1.4.0:** Added concurrent EVM/BSC balance lookup and deterministic `--entropy-hex` vector mode.
- **v1.3.0:** Added Bitcoin BIP44/BIP49 address derivation and tab-separated audit export.

See [CHANGELOG.md](CHANGELOG.md) for the complete release history.

## License

MIT License. See [LICENSE](LICENSE) for details.