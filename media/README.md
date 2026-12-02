# Media guide

[Back to the landing page](../README.md) · [Product tour](../docs/product-tour.md) · [Demo outline](../docs/demo.md)

This directory contains the public showcase graphics and reserved locations for actual product captures. The existing SVG screenshot cards and video poster are explicitly labeled placeholders.

## Asset map

| Asset | Used for | Replacement |
| --- | --- | --- |
| `banner.svg` | README identity and product summary | Keep as a conceptual banner; it is not an application screenshot |
| `screenshots/desktop-workspace.svg` | Windows project/chat workspace | A readable desktop PNG or WebP |
| `screenshots/phone-console.svg` | Android continuation of the same conversation | A phone PNG or WebP |
| `screenshots/deck-editor.svg` | Custom deck configuration | A desktop PNG or WebP |
| `screenshots/connection-settings.svg` | Paired-device / connection view | A redacted PNG or WebP |
| `demo/demo-placeholder.svg` | Demo video poster | A real video thumbnail plus a published video link |

## Replacing a screenshot

1. Add a real capture using the same descriptive stem, such as `screenshots/desktop-workspace.png`.
2. Update its image path in the [landing page](../README.md) and [product tour](../docs/product-tour.md). Keep the descriptive alt text and remove the word “placeholder” for that image.
3. Remove the corresponding SVG slot once all references point at the real capture.
4. Update the [status page](../docs/status.md) to reflect the media that is actually available.

Use original-resolution captures with readable text. Desktop and mobile images may have different aspect ratios; preserve those ratios rather than stretching the UI.

## Adding the video

Follow the [90-second outline](../docs/demo.md). Upload the recording to a public video host or a GitHub media attachment, then:

- link the README poster directly to the recording;
- add the playable link and a short description to the demo page;
- replace the placeholder poster with an actual frame;
- update the README and status page so neither still promises a missing recording.

## Capture preparation

Use a sample project, harmless commands, and short conversations. Check the intended capture area for account addresses, private paths, chat history, tokens, live pairing codes, local/public IP addresses, and unrelated windows.

A screenshot should show the product state described in its caption. A concept graphic should remain labeled as a concept graphic.

## Product information only

Do not add application source, private logs, trust stores, credentials, signing keys, or development artifacts. Only intentionally public product media belongs here.

