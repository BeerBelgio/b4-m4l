# B4~M4L

**Documentation, changelogs and support for BeerBelgio Max for Live devices, in a patch-inspired environment.**

[Visit B4~M4L](https://beerbelgio.github.io/b4-m4l/)

B4~M4L is the place to discover the devices, understand how they work and consult their guides and version histories. The website is inspired by the visual language of Max patchers. It does not host or distribute the device source code.

## Explore the site

On desktop, use EDIT to move and resize the objects in the patch. LOCK keeps the composition in place; RESET restores the default layout. Layout changes are kept for the current browser-tab session. Smaller screens use a fixed responsive layout. HELP is available in English and Italian, with automatic German, Spanish and French translations subject to editorial review. The general site is in English.

The website has its own [releases](https://github.com/BeerBelgio/b4-m4l/releases) and [changelog](CHANGELOG.md). Documentation updates do not automatically create a new website release or make a device FINAL.

## Current website — 0.13.4 maintenance release preparation

**0.13.3 was approved as the website's FINAL baseline on 23 October 2026**, after merge to `main`, a successful GitHub Pages deployment and owner verification of the updated Bridge HELP. This PATCH release refines the Bridge title, UNMAP troubleshooting, mobile documentation layout, scrollable version histories and language-request action without changing the approved Max-style behavior.

The GitHub Release and tag `0.13.3` were published on 23 October 2026 and identify the approved FINAL website baseline. This website release does **not** make either documented Max for Live device FINAL or authorize its public distribution.

The documented post-0.13.3 maintenance (HELP, Open Graph, navigation and rights/README alignment) is consolidated in source revision 0.13.4. Publication is a separate owner action after Pages verification; the 0.13.3 tag remains unchanged. See the [changelog](CHANGELOG.md) and [published releases](https://github.com/BeerBelgio/b4-m4l/releases).

The earlier 0.13.2 update is retained in the changelog as historical documentation.

## Device documentation

- **[Bridge](https://beerbelgio.github.io/b4-m4l/bridge/#help)** — connects Ableton Live to INDEX HTML, its first supported ecosystem. The guide covers **Bridge 1.3 (testing)**, updated for the December 2026 M5 compatibility-preflight and Project Resources checkpoints. Current Intel and broader portability checks remain pending; FX API v2 / Mirror is future work.
- **[CONSEQUENCE OF TIME](https://beerbelgio.github.io/b4-m4l/consequence-of-time/#help)** — an audio/time-responsive modulation device. The public HELP and version history cover the **0.1.7 REV14 private testing candidate**, preserving the musical engines and interface documented in the **0.1.6.5 illustrated baseline**. Scoped M5 checks passed; four Intel smoke tests were reported PASS by the owner, without independent Intel instrumentation or authorization to distribute the device.

**Both devices are currently in testing; neither is offered for public download through this site.** Documentation and device release status are separate.

<details>
<summary>Technical information</summary>

The repository is a self-contained static GitHub Pages site under /b4-m4l/, using native HTML, CSS, JavaScript and local fonts without third-party runtime libraries or a build step. Keep its folder structure intact; .nojekyll disables Jekyll processing. The [sitemap](https://beerbelgio.github.io/b4-m4l/sitemap.xml) covers the project pages; the HUB coordinates indexing across projects.

</details>

## Related projects and support

[BeerBelgio HUB](https://beerbelgio.github.io/) · [INDEX HTML](https://beerbelgio.github.io/index-html/) · [maxforlive.com](https://maxforlive.com/profile/user/BeerBelgio) · [Ko-fi](https://ko-fi.com/beerbelgio)

Questions and feedback: [matteo.sonodgtl@gmail.com](mailto:matteo.sonodgtl@gmail.com).

## Rights

The fonts in assets/fonts/ retain their SIL Open Font Licenses (OFL.txt). Those licenses do not cover the entire site, artwork or device software. All rights not otherwise licensed are reserved. See [LICENSE](LICENSE.md) for the applicable website terms.

BeerBelgio · Fun is a serious thing.
