# authn.io ChangeLog

## 7.9.0 - 2026-12-dd

### Added
- One-click `interact()` requests. When the mediator must use a first party
  window, it tells the polyfill, and the polyfill opens a handoff window with
  the user's click. The mediator opens the wallet chooser in that window, so
  the user does not click "Next". With no handoff window the "Next" step
  shows as before. `get()` and `store()` requests are unchanged.

## 7.8.5 - 2026-11-03

### Fixed
- Do not call `console.warn()` when a valid web app manifest is retrieved
  from any of the acceptable URLs.

## 7.8.4 - 2026-11-03

### Changed
- Update dependencies.
- Include code from external mediator libs that are not generally used
  elsewhere, reducing dependencies and simplifying development.

## 7.8.3 - 2026-10-31

### Fixed
- Register the full credential hint when a wallet is allowed. Its
  `enabledTypes`, `acceptedInput` and `acceptedProtocols` were read from the
  wrong level, so the wallet was registered without them and re-registered
  with them the next time the chooser opened.
- Adjust cross device component CSS.

## 7.8.2 - 2026-09-04

### Fixed
- Unpin and use `@bedrock/vue@6`.

## 7.8.1 - 2026-09-04

### Fixed
- Update dependencies to latest minor+patch.

## 7.8.0 - 2026-09-04

### Added
- Add "Open a wallet app on this device" and "Open a wallet website" rows
  to the wallet chooser, shown whenever a relying party supplies an
  interaction URL.
  They hand that URL to a wallet on the same device by prefixing it with
  the `interaction:` and `web+interaction:` schemes, so a wallet that
  registered a scheme without registering as a credential handler can
  receive the exchange. Previously such a wallet was unreachable: it never
  appears in the chooser, and a QR code cannot be scanned by the device
  displaying it. Addresses #166.

  The rows sit between the wallet list and the cross-device QR code, and
  use the same row styling as the wallet list. With no wallet registered
  in this browser, the wallet app row is marked as recommended.

  A single "Don't see your wallet?" heading introduces the rows and the
  cross-device QR expander together, so the chooser asks the question once
  and then lists every way to answer it: open a wallet on this device, or
  scan a code for one on another device. Without it, "Choose a Wallet"
  above and "Open a wallet..." below read as competing instructions.

  Each row appears only where it can work. The wallet app row is shown on
  a phone or tablet, where a wallet app can be installed; a desktop is
  served by the QR code instead. The wallet website row is shown only
  where `navigator.registerProtocolHandler()` exists, since nothing can
  claim a `web+` scheme without it -- in Safari the link cannot resolve
  and the browser reports the address as invalid.
- Non-API change: Allow local overrides of the development server config.
  `configs/dev.js` points `@bedrock/config-yaml` at the `configs` directory,
  so a gitignored `configs/app.yaml` overrides the tracked defaults whenever
  it is present -- with no flag to remember, so existing scripts pick it up.
  This makes config-yaml the single override channel rather than adding a
  second one beside it, and `BEDROCK_CONFIG` still takes precedence for a
  deployment. See `configs/app.yaml.example`.

### Changed
- Reword the wallet chooser's zero-wallet greeting. It described the
  browser registration model directly above the options that answer it;
  it now names the next step in one line, and points at the QR code when
  no wallet link rows are available.
- Relabel the cross-device expander "Use a wallet on another device", and
  promote "Don't see your wallet?" to a heading above it. The heading now
  introduces the same-device rows and the expander together, so the
  chooser asks once and then lists every way to answer -- rather than
  asking whether the user has a wallet directly above a list of their
  wallets.
- Increase the cross-device wallet chooser popup height to fit the wallet
  link rows. The dialog does not size itself to its content, so its height
  is maintained by hand; without the increase the Close button can scroll
  out of reach.
- Bind the development server to loopback instead of every interface.
  `configs/dev.js` set `server.bindAddr` to `['0.0.0.0']` so a Docker
  container could reach the host through `host.docker.internal`. That also
  published the dev mediator on every network the machine was attached to,
  for everyone rather than only those using the Docker path. Set
  `bindAddr: ['0.0.0.0']` in a local override to restore it.

## 7.7.0 - 2026-08-18

### Changed
- Update dependencies:
  - `@bedrock/config-yaml@4.5.0`
  - `@digitalbazaar/http-client@4.4.0`
  - `content-type@2.1`.

## 7.6.0 - 2026-07-23

### Changed
- Reword the first party wallet chooser permission dialog to describe
  the concrete action ("appear as an option when you're asked to share
  or store information on other websites") instead of the abstract
  "manage credentials for you". Addresses #150.

## 7.5.1 - 2026-06-15

### Fixed
- Pass cross-device selection by the user (e.g., the user choosing to
  "close" after scanning a QR code) to the original JS API caller.

## 7.5.0 - 2026-06-14

### Added
- Non-API change: Add an automated visual/layout test suite for the
  first party wallet chooser dialog. A dev-only `/test/wallet-chooser`
  harness route renders the dialog with fake state across wallet counts
  and the cross-device QR section (excluded from production builds);
  `npm run test:e2e` asserts layout invariants on desktop Chromium,
  WebKit, and Firefox plus emulated iPhone and Pixel phone sizes, and
  `npm run gallery` produces a browsable screenshot gallery. No
  production behavior or styles change. One overflow assertion is
  skipped pending a later CSS rework.

## 7.4.4 - 2026-06-13

### Fixed
- Make dark mode hint list items look more like buttons.
- Make adding url bar to popup window height conditional.

## 7.4.3 - 2026-06-12

### Fixed
- Close CHAPI entirely when 1p window is closed.

## 7.4.2 - 2026-06-12

### Fixed
- Reduce hint chooser popup height.

## 7.4.1 - 2026-06-12

### Fixed
- Prevent horizontal scrolling in first party mediator content area.
- Reduce third party mediator permission popup dialog height.

## 7.4.0 - 2026-06-12

### Changed
- Put the cross-device QR code behind an expander in the wallet
  chooser. The always-visible prompt ("Don't see your wallet?") keeps
  the option discoverable while leaving the dialog compact — and
  giving the wallet list more room — until the user asks for the
  code. When no wallets are registered, the QR code is the primary
  option and shows immediately, with no expander.

### Fixed
- Lay the 1p dialog out as a fixed frame around the wallet hint list:
  the header, greeting, and cross-device QR section always stay on
  screen and only the wallet list scrolls. The Close button can no
  longer scroll away, the popup window never adds a second scrollbar,
  and the QR section stays visible as an affordance at any popup
  height.
- Keep the 1p dialog content panel exactly filling the popup, so the
  page background no longer shows through below or beside the panel
  (visible as black bands in dark mode).
- Fix the wallet hint list's custom scrollbar styling (an invalid
  `scrollbar-width` value, and Chromium 121+ ignoring
  `::-webkit-scrollbar*` rules when standard scrollbar properties are
  also set) so the list reliably shows a persistent scrollbar as the
  affordance that more wallets are available.

## 7.3.1 - 2026-06-12

### Fixed
- Keep the 1p dialog content panel filling the popup height so the page
  background no longer shows through below short content (visible as a
  black band in dark mode).

## 7.3.0 - 2026-06-12

### Changed
- Update dependencies:
  - `@bedrock/config-yaml@4.3.3`
  - `@bedrock/core@6.3.0`
  - `@bedrock/express@8.7.0`
  - `@bedrock/server@5.1.0`
  - `@bedrock/views@12.0.0`
  - `@bedrock/vue@5.1.0`
  - `@bedrock/web@3.1.0`
  - `@bedrock/web-fontawesome@2.1.0`
  - `@bedrock/webpack@11.6.1`
  - `@digitalbazaar/http-client@4.3.0`
  - `credential-mediator-polyfill@4.0.0`
  - `vue@3.5.38`
  - `vue-router@4.6.4`
  - `web-request-mediator@3.0.0`
  - `web-request-rpc@3.0.1`.

### Fixed
- Use node 24 in dockerfile.

## 7.2.0 - 2026-06-12

### Added
- Render the relying party's interaction URL (`protocols.interact`) as a
  QR code in the wallet chooser, with a post-scan "Close" button, so the
  user can continue the exchange with a wallet on another device. The
  section appears for credential requests and storage and only when a
  valid interaction URL is present.

### Fixed
- Fit the allow wallet popup buttons on browsers with tall popup window
  chrome (e.g. Firefox).
- Allow the first party dialog to scroll when its content is taller than
  the popup window.

## 7.1.1 - 2024-02-05

### Fixed
- Update dependencies in Github workflows.

## 7.1.0 - 2024-02-03

### Added
- Load web app manifests from both `manifest.json` and `manifest.webmanifest` files.

## 7.0.0 - 2023-11-27

### Changed
- **BREAKING**: Disable Web Share bridge to native apps in every browser.

## 6.0.0 - 2023-11-02

### Changed
- **BREAKING**: Always assume partitioned storage for every browser.

## 5.5.0 - 2023-08-15

### Changed
- Change "Remember my choice" default to `false`.

## 5.4.0 - 2023-08-15

### Changed
- Reword store credential modal text.

## 5.3.0 - 2023-08-08

### Changed
- Deploy on node 20.x.

## 5.2.1 - 2023-08-08

### Fixed
- Do not show any mediator UI when `hide()` is called.

## 5.2.0 - 2023-03-23

### Added
- Ensure `credential_handler.url` origin matches app manifest origin.

## 5.1.2 - 2023-03-13

### Fixed
- Fix popup blocking of dialog for credential handlers that receive
  requests via URL.

## 5.1.1 - 2023-03-12

### Fixed
- Handle case that Web app manifest for a registered hint cannot
  be retrieved by building `handlerInfo` from existing locally
  stored hint information.

## 5.1.0 - 2023-03-10

### Added
- Add support for registering credential handlers that specify
  that they wish to receive input via `url` instead of `event`.
  These handlers will receive any protocol URLs specified by
  relying parties using protocol names that match any of the
  accepted protocols announced by the credential handler's
  `manifest.json`. The RP request information, including the
  credential request origin and the matching protocol URLs
  will be sent via a `request` query parameter as stringified
  JSON to the credential handler URL.

## 5.0.4 - 2023-03-03

### Fixed
- Use `@bedrock/webpack@9.0.1` to get updated subdependencies.

## 5.0.3 - 2023-02-24

### Fixed
- Use `web-request-mediator@2.0.5` to resolve issues with browsers
  that cannot check permissions in a third party context due to
  lack of any storage capability (not even ephemeral storage).

## 5.0.2 - 2023-02-23

### Fixed
- Use node 16 in Dockerfile for deployment.

## 5.0.1 - 2023-02-22

### Fixed
- Fix first party dialog CSS.
- Use `vue-web-request-mediator@6.0.1`.

## 5.0.0 - 2023-02-22

### Changed
- **BREAKING**: Use Vue 3 to implement UI. UI functionality should be
  generally the same as the previous 4.10 version.

## 4.10.0 - 2023-02-22

### Changed
- Internal refactoring to separate core mediator code from Vue
  UI code.
- Use `web-request-mediator@2.0.3` and `credential-mediator-polyfill@3` to
  get latest fixes and better browser storage management.
- Use `vue-web-request-mediator@6` for Vue 3 implementation.
- Update github packaging actions.

## 4.9.3 - 2023-01-26

### Fixed
- Update 1p/3p platform detection based on the use of Google Chrome
  specifically. Previously feature detection could be used to check
  for the Storage Access API, but this no longer works because it
  is present in Google Chrome even when cookies are not partitioned.
- Fix popup resize bugs via `web-request-rpc@2.0.3`.

## 4.9.2 - 2022-11-17

### Fixed
- Use `web-request-rpc@2.0.2` to avoid chromium mouse event bug.

## 4.9.1 - 2022-11-09

### Fixed
- Use `web-request-rpc@2.0.1` to avoid chromium-based browsers focus bug.

## 4.9.0 - 2022-10-25

### Added
- Include `web` `credentialRequestOptions` in WebShare payload.

## 4.8.0 - 2022-08-17

### Changed
- Update links to repos and documentation.

## 4.7.0 - 2022-06-21

### Changed
- Use `credential-mediator-polyfill@2.2` to fix storage on browsers
  like Chromium on Debian with 3rd party storage manually disabled.

## 4.6.1 - 2022-06-15

### Fixed
- Allow web app manifest cache storage to fail gracefully instead
  of blocking loading web app manifests.

## 4.6.0 - 2022-06-15

### Changed
- Use cookie driver for brave browser storage.

## 4.5.0 - 2022-06-14

### Changed
- Use `Credential Offer` instead of `Credential Request` in web share.

## 4.4.0 - 2022-06-14

### Changed
- Further clarify in UX that web share button is a different choice
  from the other options in the list.

## 4.3.0 - 2022-06-14

### Changed
- Make web share button on similar footing to hint options to improve
  UX. A future change should integrate the native app choice as just
  another hint option in the list (visually).

## 4.2.0 - 2022-06-14

### Added
- Add web share text to improve UX.

## 4.1.0 - 2022-06-13

### Added
- Include title in native web share.

## 4.0.0 - 2022-06-13

### Changed
- **BREAKING**: Add 1p (first party) flows for non-chrome browsers to
  eliminate the use of partitioned storage.
- **BREAKING**: Require `credential_handler` section in `manifest.json`
  files served from credential handler (aka digital wallet) sites in
  order for permission to be granted to allow a site to provide a
  credential handler to a user.
- **BREAKING**: Deprecate hints and registrations via public APIs.

## 3.1.0 - 2022-04-xx

### Added
- Add button to share requests with native apps if Web
  Share is available on the client platform.

## 3.0.2 - 2022-04-01

### Fixed
- Fix serving of main html view and update related deps:
  - `bedrock-views@8.1`
  - `bedrock-webpack@4.2`.

## 3.0.1 - 2022-03-31

### Fixed
- Add missing `bedrock-config-yaml` dependency.

## 3.0.0 - 2022-03-31

### Added
- Add Dockerfile and packaging workflow.

### Changed
- **BREAKING**: Modify application's default configuration.

## 2.0.0 - 2022-03-19

### Changed
- **BREAKING**: Change timeout for loading web app manifests to
  be 1 second. Fallbacks for display are used if it takes any site
  longer than a second to serve their web app manifest.
- Improve UI responsiveness when web app manifests can't be quickly
  by decreasing the timeout to 1 second and showing the UI with
  loading spinners if it takes more than 1 frame for any cached
  hints / data to be loaded.

## 1.0.0 - 2022-01-18

### Notes
- Initial tagged release after being in production for a long time.

### Added
- Add core files.

- See git history for changes previous to this release.
