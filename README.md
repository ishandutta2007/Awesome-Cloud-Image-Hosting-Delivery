# Awesome-Cloud-Image-Hosting-Delivery

## Top Cloud Image Hosting & Delivery Tools Ecosystem



<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud Image Hosting & Delivery" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Image-Hosting-Delivery/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Image-Hosting-Delivery?style=flat-square" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Image-Hosting-Delivery/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Image-Hosting-Delivery?style=flat-square" alt="Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Image-Hosting-Delivery/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-Image-Hosting-Delivery?style=flat-square" alt="Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Image-Hosting-Delivery/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-Image-Hosting-Delivery?style=flat-square" alt="License"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Image-Hosting-Delivery/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>



---



# 🚀 Awesome Cloud Image Hosting & Delivery



> 🌟 A curated directory of leading Cloud Image & Media Hosting, On-the-Fly Transformation & Global CDN Delivery platforms, and open-source image processing (`imgproxy`, `Thumbor`, `Sharp`, `libvips`, `Imagor`), self-hosted media libraries (`Immich`, `Photoprism`), and object storage (`MinIO`, `Garage`, `SeaweedFS`) repositories.



---



## 📌 Overview



Images and rich media account for over **60% of total web page weight**, directly impacting Core Web Vitals (**Largest Contentful Paint — LCP**), mobile conversion rates, and bandwidth bills. Modern **Cloud Image Hosting & Delivery** platforms eliminate manual build-time image pipelines by combining **durable cloud object storage**, **URL-driven on-the-fly resizing, smart cropping & AI background removal**, **automatic next-gen format negotiation (`AVIF`, `WebP`, `JPEG XL`)**, and **global edge CDN caching**.



This repository tracks the modern Cloud Image Hosting & Delivery landscape across two distinct layers:

- ☁️ **SaaS / Hosted Platforms**: Enterprise Digital Asset Management (DAM), real-time image/video optimization CDNs, file uploader SDKs, and cloud storage + edge delivery platforms (e.g., Amazon S3 + CloudFront, Cloudflare Images, Cloudinary, Mux, Imgix, Bunny.net / Bunny Stream, ImageKit, Uploadcare, Filestack, Sirv).

- 🛠️ **Open-Source GitHub Projects**: High-throughput on-the-fly image processing servers (`imgproxy`, `Thumbor`, `Imagor`, `imaginary`, `IPX`, `picfit`), foundational C/Rust/Node image engines (`libvips`, `Sharp`, `imageflow`), self-hosted S3 object storage (`MinIO`, `SeaweedFS`, `Garage`), upload widgets (`Uppy`, `FilePond`), and self-hosted media platforms (`Immich`, `PhotoPrism`).



---



## 📑 Table of Contents



- [💡 Core Cloud Image Hosting & Delivery Concepts](#-core-cloud-image-hosting--delivery-concepts)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 Core Cloud Image Hosting & Delivery Concepts



| Concept / Mechanism | Full Form / Standard | Primary Focus |

|:---|:---|:---|

| **On-the-Fly URL Transformations** | Dynamic Resizing, DPR Scaling, Focal-Point Cropping & Watermarking | ⚡ Generating responsive device-specific image variants dynamically via signed URL parameters and caching them at the edge. |

| **Next-Gen Codec Content Negotiation** | Automatic `Accept` Header Detection (`AVIF`, `WebP`, `JXL`, `HLS/DASH`) | 📦 Serving 40%–70% smaller next-generation image and adaptive video formats automatically based on client browser support. |

| **Origin Shielding & S3 Storage Coupling** | Decoupled Object Storage (`S3/R2/GCS`) + Edge Cache Purging | 🌍 Pulling master assets from S3-compatible buckets while serving transformed derivatives from 300+ global edge PoPs. |



---



## 📊 Sector Overview & Market Dynamics



> The global Image Optimization, Digital Asset Management (DAM), and Media Delivery CDN market exceeds **$8.5 billion+** in 2026 and is projected to surpass **$21 billion by 2033** (**13.8%+ CAGR**), driven by e-commerce visual commerce, generative AI media pipelines, and Core Web Vitals SEO standards. Hyperscale and specialized SaaS leaders (**Amazon S3 + CloudFront**, **Cloudflare Images**, **Cloudinary**, **Imgix**, **ImageKit**, **Bunny.net**, **Uploadcare**, **Mux**, **Filestack**, **Sirv**) dominate commercial delivery, while open-source engines (**imgproxy**, **libvips**, **Sharp**, **Thumbor**, **Imagor**, **MinIO**, **Uppy**) allow teams to self-host zero-markup media pipelines.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial Cloud Image Hosting, Real-Time Media Transformation, and Edge Delivery platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Formats, Transforms & Storage | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Amazon S3 (+ CloudFront)](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 Industry-standard durable cloud object storage paired with Amazon CloudFront CDN and Serverless Image Handler for global asset delivery. | Any binary/image/video format; 99.999999999% durability; CloudFront edge caching | **Pay-as-you-go** (S3 Standard from **$0.023/GB-mo** + CloudFront data transfer from **$0.085/GB**) | **Permanent Free Tier**: **1 TB/month** CloudFront data transfer out & 10M HTTP requests free forever (+12-mo S3 free tier) |

| **[Cloudflare Images](https://cloudflare.com)** | **~$35B–$45B+ Public Market Cap** (NYSE: NET) | ☁️ End-to-end image storage, on-the-fly resizing, face/smart cropping, and automatic AVIF/WebP delivery across Cloudflare's 330+ city network. | AVIF, WebP, JPEG, PNG, GIF, SVG; signed URLs, flexible variants, R2 S3 integration | **$5/month** per 100,000 images stored + **$1/month** per 100,000 images delivered (zero egress fees) | **Permanent Free Tier**: **5,000 unique image transformations/month** free forever via Cloudflare Image Transformations |

| **[Cloudinary](https://cloudinary.com)** | **~$2B+ Valuation** ($100M+ raised; Blackstone Growth backed) | 🌤️ Enterprise Programmable Media & DAM platform offering AI generative fill/background removal, URL transforms, and multi-CDN delivery. | AVIF, WebP, JPEG XL, HEIC, MP4/HLS; AI upscaling, auto-tagging, React/Next.js SDKs | **$89/month** (Plus plan with 225 monthly credits; Advanced **$224/mo**; Enterprise custom-quoted) | **Permanent Free Tier**: **25 monthly credits** free forever (up to 25 GB storage/bandwidth or 25K transformations) |

| **[Mux](https://mux.com)** | **$1B+ Valuation** ($175M+ raised, Series D unicorn; a16z & Accel) | 🎬 Developer-first API platform for instant video/audio hosting, just-in-time adaptive bitrate streaming, and dynamic thumbnail/GIF generation. | HLS/DASH video, instant storyboard sprites, animated GIFs/WebP thumbnails, AI captions | **Pay-as-you-go** (Storage from **$0.003/min/mo** + delivery from **$0.00096/min**; $10/mo starter minimum) | **Permanent Free Tier**: **$20 in free monthly credits** on Starter plan / free test assets for developers |

| **[Imgix](https://imgix.com)** | **~$250M+ Est. Valuation** ($30M+ raised; Shutterstock partner) | 🖼️ Real-time image processing and global CDN rendering engine connecting directly to S3, GCS, Azure Blob, or web folders via 100+ URL params. | AVIF, WebP, JPEG, PNG, PDF/video thumbnails; focal-point crop, palette extraction, blurhash | **$75/month** (Basic plan up to 1,000 origin images & 100 GB bandwidth; Growth **$300/mo**) | **Permanent Free Tier**: Free Starter plan covering up to **1,000 origin images** and **10 GB/month** CDN bandwidth |

| **[Bunny.net (Bunny Optimizer & Stream)](https://bunny.net)** | **Bootstrapped / Profitable** (European global edge CDN leader) | 🐰 Ultra-fast, developer-loved global CDN with **Bunny Storage**, **Bunny Optimizer** (on-the-fly WebP/AVIF & resizing), and **Bunny Stream**. | WebP, AVIF, CSS/JS minification, HLS video transcoding, S3-compatible edge storage | **Pay-as-you-go** (CDN from **$0.01/GB**; Storage **$0.01/GB/mo**; Optimizer **$9.50/mo** flat unlimited transforms) | **No permanent free tier**; **14-day free trial** with full access to CDN, Optimizer & Storage |

| **[ImageKit](https://imagekit.io)** | **Bootstrapped / Profitable** (Global media optimization SaaS) | ⚡ Real-time image and video optimization, DAM, and multi-CDN delivery platform plugging into existing S3/GCS/Magento/Shopify origins in minutes. | AVIF, WebP, smart crop, AI background removal/upscale, 40+ URL transforms, framework SDKs | **$49/month** (Lite plan with 225 GB bandwidth; Pro **$89/mo**; Enterprise custom-quoted) | **Permanent Free Tier**: **20 GB bandwidth/month** + **20 GB media library storage** free forever |

---

## 🛠️ Open-Source GitHub Projects

Open-source image processing servers, foundational C/Node/Go engines, self-hosted S3-compatible object storage, upload widgets, and self-hosted media libraries.

### 🌟 Top Open-Source Repositories (Ranked by Stars)

1. **[Immich](https://github.com/immich-app/immich)** [![GitHub stars](https://img.shields.io/github/stars/immich-app/immich?style=social&color=white)](https://github.com/immich-app/immich/stargazers) — High-performance self-hosted photo and video management solution with mobile backup, ML facial recognition, and hardware transcoding.
2. **[MinIO](https://github.com/minio/minio)** [![GitHub stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers) — High-performance, S3-compatible distributed object storage server widely used as the origin store for cloud image pipelines.
3. **[PhotoPrism](https://github.com/photoprism/photoprism)** [![GitHub stars](https://img.shields.io/github/stars/photoprism/photoprism?style=social&color=white)](https://github.com/photoprism/photoprism/stargazers) — AI-powered self-hosted app for browsing, organizing, and sharing your personal photo and RAW media collection.
4. **[SeaweedFS](https://github.com/seaweedfs/seaweedfs)** [![GitHub stars](https://img.shields.io/github/stars/seaweedfs/seaweedfs?style=social&color=white)](https://github.com/seaweedfs/seaweedfs/stargazers) — Fast distributed storage system for billions of blobs, objects, files, and data lakes with S3 API compatibility.
5. **[Sharp](https://github.com/lovell/sharp)** [![GitHub stars](https://img.shields.io/github/stars/lovell/sharp?style=social&color=white)](https://github.com/lovell/sharp/stargazers) — High-performance Node.js image processing library powered by `libvips` for resizing, cropping, and converting to WebP/AVIF/JPEG.
6. **[Uppy](https://github.com/transloadit/uppy)** [![GitHub stars](https://img.shields.io/github/stars/transloadit/uppy?style=social&color=white)](https://github.com/transloadit/uppy/stargazers) — Sleek, modular open-source JavaScript file uploader with direct-to-S3, Tus resumable uploads, and image editor plugins.
7. **[FilePond](https://github.com/pqina/filepond)** [![GitHub stars](https://img.shields.io/github/stars/pqina/filepond?style=social&color=white)](https://github.com/pqina/filepond/stargazers) — Flexible JavaScript file upload library with smooth image previews, client-side resizing, and drag-and-drop UX.
8. **[libvips](https://github.com/libvips/libvips)** [![GitHub stars](https://img.shields.io/github/stars/libvips/libvips?style=social&color=white)](https://github.com/libvips/libvips/stargazers) — Demand-driven, horizontally threaded C image processing library with low memory footprint, powering Sharp, imgproxy, and Imagor.
9. **[imgproxy](https://github.com/imgproxy/imgproxy)** [![GitHub stars](https://img.shields.io/github/stars/imgproxy/imgproxy?style=social&color=white)](https://github.com/imgproxy/imgproxy/stargazers) — Fast, secure standalone Go + `libvips` server for resizing, converting, and optimizing remote images on the fly.
10. **[Thumbor](https://github.com/thumbor/thumbor)** [![GitHub stars](https://img.shields.io/github/stars/thumbor/thumbor?style=social&color=white)](https://github.com/thumbor/thumbor/stargazers) — Smart, open-source Python imaging service offering on-demand cropping, face/feature detection, and CDN-friendly URLs.
11. **[imaginary](https://github.com/h2non/imaginary)** [![GitHub stars](https://img.shields.io/github/stars/h2non/imaginary?style=social&color=white)](https://github.com/h2non/imaginary/stargazers) — Fast HTTP microservice written in Go for high-level image processing backed by `libvips`.
12. **[Imagor](https://github.com/cshum/imagor)** [![GitHub stars](https://img.shields.io/github/stars/cshum/imagor?style=social&color=white)](https://github.com/cshum/imagor/stargazers) — Fast, Docker-ready image processing server and Go library using `libvips` with Thumbor-compatible URL syntax.
13. **[IPX](https://github.com/unjs/ipx)** [![GitHub stars](https://img.shields.io/github/stars/unjs/ipx?style=social&color=white)](https://github.com/unjs/ipx/stargazers) — High-performance, framework-agnostic image optimizer built on `sharp` and `svgo` (powering Nuxt Image).
14. **[picfit](https://github.com/thoas/picfit)** [![GitHub stars](https://img.shields.io/github/stars/thoas/picfit?style=social&color=white)](https://github.com/thoas/picfit/stargazers) — Simple, fast Go image resizing server supporting S3, GCS, and local storage backends.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Image-Hosting-Delivery&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Image-Hosting-Delivery&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud Image Hosting & Delivery**! 🙏 If you found this curated list helpful:

- ⭐ **Star** this repository on GitHub to help others discover it
- 🍴 **Fork** it to customize or contribute your favorite tools
- 📢 **Share** it with your team and developer community
- ☕ **[Buy Me a Coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!

---

## 🤝 How to Contribute

Contributions are warmly welcome! Please open a Pull Request or Issue to suggest new Cloud Image Hosting & Delivery SaaS platforms, open-source repositories, or updated pricing/valuation data.

---

## ⚖️ Disclaimer

Pricing, free tier limits, and company valuations/market caps are based on publicly available information and are subject to change. Always verify current terms on the respective provider's official website.
