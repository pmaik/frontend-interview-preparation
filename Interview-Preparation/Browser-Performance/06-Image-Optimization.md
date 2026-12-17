# Image Optimization

## Overview
Image optimization reduces transfer size and decoding work while maintaining suitable visual quality. It also improves loading priority and prevents layout shifts. Choose the right format, dimensions and loading strategy for each image.

## 1. Formats
| Format | Typical use |
|---|---|
| JPEG | Photographs, broad compatibility |
| PNG | Lossless graphics and transparency |
| WebP / AVIF | Efficient modern photographic and graphic formats |
| SVG | Scalable icons and illustrations |

Actual compression and decoding cost depend on the image and encoder. Avoid untrusted SVG markup because it can contain active content in some embedding contexts.

## 2. Responsive images
```html
<img src="photo-800.webp"
     srcset="photo-400.webp 400w, photo-800.webp 800w, photo-1200.webp 1200w"
     sizes="(max-width: 600px) 100vw, 600px"
     width="1200" height="800" alt="Product photo">
```
The browser chooses a candidate using the expected display size, device pixel ratio and other factors. Use picture for art direction or format alternatives. Width and height establish an intrinsic aspect ratio; CSS can still make the image responsive.

## 3. Loading strategy
Use loading=lazy for offscreen images. For an important hero image, make it discoverable in initial HTML and consider fetchpriority=high. Preload only when discovery is delayed. Use an image CDN or build pipeline to generate appropriate variants and cache them.

## 4. Next.js example
```jsx
import Image from 'next/image';
<Image src="/product.jpg" width={800} height={600}
       sizes="(max-width: 600px) 100vw, 600px" alt="Product" />
```
Next.js Image can generate optimized variants depending on configuration. Use the appropriate eager/preload option for your installed Next.js version for critical images.

## Important Points to Remember
- CSS resizing does not reduce downloaded bytes.
- Compression, dimensions, caching and discovery all matter.
- Provide meaningful alt text; use empty alt for decorative images.

## Common Follow-up Questions
**srcset vs sizes?** srcset lists candidates; sizes describes expected display width for width descriptors.

**How do images affect CLS?** Missing reserved dimensions can cause content to move when images load.

**Is AVIF always best?** No, compare quality, file size, decoding and compatibility.
