# QR Preflight by VividQR

Scan QR codes in images, PDFs and videos before you print or publish.

Flag low contrast and narrow margins before artwork ships. See which pages repeat a URL, find codes by timestamp in video and save an HTML or JSON report. After downloading the scanner, the action works offline by default.

![qrcheck terminal demo](https://raw.githubusercontent.com/vividqr/qrcheck/main/docs/demo.gif)

## Usage

After checking out your repository, add the action to your job. Use the `version` input to pin the scanner separately.

```yaml
- uses: vividqr/qrcheck-action@v1.0.1
  with:
    path: artwork/flyer.png
    report: qr-report.html
```

| Input | Default | Description |
| --- | --- | --- |
| `path` | required | Local file or directory to scan |
| `report` | empty | New HTML report path |
| `interval` | empty | Video sampling interval in seconds |
| `check-links` | `false` | Request decoded HTTP(S) destinations |
| `version` | `latest` | Latest stable qrcheck release or explicit `vX.Y.Z` tag |

Images work directly. PDFs require `pdftoppm` and videos require FFmpeg on the runner. Install these dependencies in your workflow if needed.

The action fails when qrcheck returns a nonzero exit status. Status 1 indicates warnings or missing codes, and status 2 indicates an input or processing error. Check expected code counts and test physical proofs separately.

## Privacy

Link checks are opt-in and send GET requests to decoded destinations, which may count visits or activate links. Use trusted inputs only. Logs and reports can contain complete URLs and query tokens. Review reports before uploading them as artifacts.

## Learn more

- [Full qrcheck CLI manual](https://github.com/vividqr/qrcheck#readme)
- [VividQR](https://www.vividqr.app/)
- [Free VividQR web checker](https://www.vividqr.app/qr-code-stopped-working)

The action downloads the selected release and verifies its archive against the release's SHA256SUMS file. Linux and macOS runners are supported. MIT licensed.
