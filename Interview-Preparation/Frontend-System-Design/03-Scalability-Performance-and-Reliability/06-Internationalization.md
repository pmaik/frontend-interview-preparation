# Internationalization

## Overview

Internationalization (i18n) prepares software for different languages and regions. Localization (l10n) adapts it to a particular locale. Design for more than translated strings: dates, currency, plural rules, text direction and layout also vary.

## Design approach

Store messages by stable keys in locale files, load only needed translations, and provide a fallback locale. Use ICU-style messages or a library for pluralization. Avoid concatenating translated fragments because grammar differs across languages. Set document lang and dir, and use CSS logical properties such as margin-inline-start.

```ts
const locale = 'en-IN';
const price = new Intl.NumberFormat(locale, {
  style: 'currency', currency: 'INR'
}).format(12500);
const date = new Intl.DateTimeFormat(locale, {
  dateStyle: 'medium', timeZone: 'Asia/Kolkata'
}).format(new Date('2026-12-17T10:00:00Z'));
```

## System design considerations

Use locale in public route or cache identity when responses differ by language. Keep server and client locale/time zone consistent during hydration. Store timestamps in an unambiguous format and format at presentation time. Currency formatting is not currency conversion. Support longer text and right-to-left layouts. For public localized pages, use appropriate canonical and hreflang metadata.

## Interview follow-ups

**How do you avoid loading all languages?** Split translation bundles by locale and feature.

**How do you test translations?** Use pseudo-localization, RTL testing, missing-key checks and locale-specific formatting tests.

**What causes locale hydration mismatch?** Different server and browser locale or time zone defaults; pass explicit values.
