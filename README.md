# plinth-runtime-binaries

Signed yt-dlp catalog for [Plinth](https://github.com/fabwaseem/plinth).

Plinth downloads yt-dlp at runtime so it can keep up with site changes without a new app release. The app reads `runtime-index-v1.json` from this repository and only trusts it after verifying `runtime-index-v1.sig`.

Website: https://plinth.fabwaseem.com

[MIT](LICENSE) · Built by [Waseem Anjum](https://fabwaseem.com)
