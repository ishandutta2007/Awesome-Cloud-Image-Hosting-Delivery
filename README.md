# Awesome-Cloud-Image-Hosting-Delivery

# Top Cloud Image Hosting & Delivery Tools Ecosystem

<p align="center">
  <a href="https://github.com"><img src="https://shields.io✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
  <img src="https://shields.io" alt="Stars"/>
  <img src="https://shields.io" alt="Forks"/>
  <img src="https://shields.io" alt="Issues"/>
  <img src="https://shields.io" alt="License"/>
  <img src="https://shields.io" alt="PRs Welcome"/>
  <a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>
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
