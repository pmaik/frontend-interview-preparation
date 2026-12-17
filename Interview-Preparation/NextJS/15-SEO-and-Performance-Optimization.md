# SEO and Performance Optimization

**Interview priority: High**

## 1. Interview-ready overview

Next.js provides server rendering, static generation, metadata APIs, image and font optimization, route-based code splitting and navigation prefetching. These features can improve discoverability and user experience when configured correctly. Next.js does not guarantee higher search rankings or faster pages automatically.

## 2. Metadata and SEO

``` tsx
// app/products/page.tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Products | Example Store',
  description: 'Explore our product catalog.',
  alternates: { canonical: 'https://example.com/products' },
};
```

Use `generateMetadata` for dynamic page metadata in Server Components. Provide descriptive titles, canonical URLs, semantic HTML, accessible content, sitemap and robots configuration. Robots rules are not access control. Pages Router commonly uses `next/head` for page metadata.

## 3. Image and font optimization

``` tsx
import Image from 'next/image';

export default function Hero() {
  return <Image src="/hero.jpg" alt="Product collection"
    width={1200} height={600} sizes="100vw" />;
}
```

`next/image` can generate responsive optimized images when the configured loader supports it. Width and height reserve aspect ratio and help prevent CLS. Avoid lazy-loading the LCP image; use the appropriate eager loading or preload option for the installed Next.js version. Configure allowed remote image sources.

`next/font` helps self-host fonts and can reduce layout shifts through fallback adjustments.

## 4. Reduce client JavaScript

Use Server Components for noninteractive UI. Dynamically import heavy client widgets when they are not required initially. Avoid importing large libraries into shared client layouts unnecessarily.

``` tsx
'use client';
import dynamic from 'next/dynamic';
const Chart = dynamic(() => import('./Chart'), {
  loading: () => <p>Loading chart...</p>,
});
```

## 5. Practical optimization decisions

  ------------------------------------------------------------------------------------------------
  Problem                             Possible solution
  ----------------------------------- ------------------------------------------------------------
  Slow LCP                            Optimize hero image, server latency and critical resources

  Poor INP                            Reduce client JS, long tasks and expensive updates

  High CLS                            Reserve image and skeleton dimensions

  Slow public pages                   Consider SSG or ISR and CDN caching

  Slow dashboard                      Parallel fetching, virtualization, client query caching
  ------------------------------------------------------------------------------------------------

Measure with Chrome DevTools, Lighthouse and real-user Core Web Vitals. Good thresholds at the 75th percentile are LCP \<= 2.5s, INP \<= 200ms and CLS \<= 0.1. Lab results and field results are not interchangeable.

## 6. Common interview questions

**Does SSR guarantee good SEO?** No. It can make content available in initial HTML, but content quality, crawlability, metadata and many other factors matter.

**Is SSG always better than SSR?** No. Choose based on freshness, personalization and scalability.

**Does Next.js automatically split code?** It provides route-level splitting; developers can further split expensive client components.

**How would you optimize a React-to-Next.js migration?** Measure before and after using comparable conditions, choose rendering strategies per route, reduce client bundles, optimize assets and verify SEO metadata and crawlability. Report measured improvements rather than claiming an assumed ranking increase.
