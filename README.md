# Qora Whitepaper

**Self-custody BEP-20 vaults with two independent keys on BNB Smart Chain.**

Qora is a vault where every outbound action needs the owner wallet and a one-time WOTS+ signature verified on chain with keccak256. A stolen wallet key or a quantum attack on ECDSA is not enough to move funds. The second key is derived on the user's device from a separate 24-word mnemonic and never leaves the client.

## Read

- [Whitepaper (Markdown)](./whitepaper.md)
- [Whitepaper (PDF)](./whitepaper.pdf)

## Live on BNB Smart Chain

| Contract | Address |
| --- | --- |
| `QoraFactory` | [`0x7095cd9a5472596399194EE01e9F46c99E4C9e21`](https://bscscan.com/address/0x7095cd9a5472596399194EE01e9F46c99E4C9e21) |
| `QoraVault` implementation | [`0x7169D0E1a98b5406755ac409e45d6460E14eddA9`](https://bscscan.com/address/0x7169D0E1a98b5406755ac409e45d6460E14eddA9) |

Source is verified on Sourcify. BscScan source verification is pending. The contracts are not audited.

## Links

- Website and documentation: [qora.sh](https://qora.sh)
- App: [app.qora.sh](https://app.qora.sh)
- Desktop: [qora.sh/download](https://qora.sh/download)
- Main repository: [QoraLab/qora](https://github.com/QoraLab/qora)
- X: [@qoradotsh](https://x.com/qoradotsh)

## License

MIT. See [LICENSE](./LICENSE).
