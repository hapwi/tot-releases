# Tot

Tot is your head developer and project lead across your software projects. Give it an outcome in chat and it can coordinate coding work in separate project threads, follow up on results, and keep track of decisions between conversations. A Tot host keeps your conversation, projects, and work in one place. Other devices can connect to that same host.

This is Tot's public issue tracker and download page. The application source remains private until a future open-source release. There is no announced date for that release.

## Report a bug or suggest a feature

Search [existing issues](https://github.com/hapwi/tot-releases/issues) first. If there is no match, [report a bug](https://github.com/hapwi/tot-releases/issues/new?template=bug.yml) or [suggest a feature](https://github.com/hapwi/tot-releases/issues/new?template=feature.yml).

Issues are public. Remove credentials, pairing links, and private project details before posting or attaching anything.

## Download Tot

Open [Releases](https://github.com/hapwi/tot-releases/releases) for public desktop builds and release notes. If no release is listed, public desktop downloads are not available yet. Check the release notes for minimum OS requirements and known limitations.

| Platform | Choose under **Assets** | To open |
| --- | --- | --- |
| macOS on Apple Silicon | `Tot-VERSION-darwin-arm64.zip` | Unzip it, move `Tot.app` to Applications, and open it. |
| Linux x86-64 | `Tot-VERSION-linux-x64.AppImage` | Mark the AppImage as executable, then open it. |

Replace `VERSION` with the version shown on the release. Use the attached app downloads, not GitHub's automatic **Source code** archives. Those archives contain this repository's feedback files, not the Tot application. If the release includes `SHA256SUMS`, compare the SHA-256 of your download with the entry for that exact filename. Use `shasum -a 256` on macOS or `sha256sum` on Linux with the downloaded filename.

On first launch, choose **Host on this computer** to set up Tot or **Connect to existing Tot** to use a host you already have.

## Tot for iPhone

Tot for iPhone will be available through TestFlight soon, after we finish the last touches. The iPhone app connects to an existing Tot host. We'll add the TestFlight invitation here when the beta opens.
