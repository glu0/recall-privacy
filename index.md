---
layout: default
title: Recall — Privacy Policy
---

# Recall — Privacy Policy

Recall is a screenshot organizer that runs on your iOS device.

## What stays on your device

Every screenshot you save stays on your device. Recall never uploads
images, never copies them to a backend.

## What leaves your device

When AI analysis is enabled, the OCR text Recall extracts from a
screenshot is sent to one AI provider:

- On the default **Recall** plan: our Cloudflare Worker proxy, which
  forwards the text to Google Gemini Flash 2.5. We do not log,
  retain, or store this text.
- If you choose **Bring-your-own-key** (Anthropic / OpenAI-compatible):
  the OCR text goes directly from your device to your chosen provider.
  Our server is fully out of the path.

## Identity

Recall does not require an account. The only thing identifying your
device on our backend is an anonymous random token generated locally
and stored in your iOS Keychain. You can find a short reference for
this device under Settings → Subscription → Device.

## No tracking, no analytics

Recall does not embed analytics, advertising, crash reporters, or
third-party trackers.

## Contact

Questions: [neoixv@gmail.com](mailto:neoixv@gmail.com)

_Last updated: May 2026_
