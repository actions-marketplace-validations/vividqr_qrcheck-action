# QR Preflight by VividQR

Scan local artwork with [qrcheck](https://github.com/slawekradzyminski/qrcheck) on Linux and macOS GitHub runners. The action downloads the selected release and verifies its archive against the release's SHA256SUMS file.

## Usage

After checking out your repository, add the action to a job. To pin the scanner separately, set the version input.

```yaml
- uses: slawekradzyminski/qrcheck-action@v1.0.0
  with:
    path: artwork/flyer.png
    report: qr-report.html
```

| Input | Default | Description |
| --- | --- | --- |
| `path` | required | Local file or directory to scan |
| `report` | empty | New HTML or JSON report path |
| `interval` | empty | Video sampling interval in seconds |
| `check-links` | `false` | Request decoded HTTP(S) destinations |
| `version` | `latest` | Latest stable qrcheck release or explicit `vX.Y.Z` tag |

Images work directly. PDFs require `pdftoppm` and videos require FFmpeg on the runner. Install these dependencies in your workflow if needed.

The action fails when qrcheck returns a nonzero exit status. Status 1 indicates warnings or missing codes, and status 2 indicates an input or processing error. Check expected code counts and test physical proofs separately.

## Privacy

Scanning is offline after downloading the tool. Link checks are opt-in and send GET requests to decoded destinations, which may count visits or activate links. Use trusted inputs only. Logs and reports can contain complete URLs and query tokens. Review reports before uploading them as artifacts.

MIT licensed. The scanner is from [VividQR](https://www.vividqr.app/).
