---
title: 'Review: MacBook Pro 14" (M5 Pro)'
layout: post
categories: reviews
date: 2026-12-22
og_image: macbook-pro-m5.png
---

A couple of years ago, when I [reviewed the MacBook Pro with the M3 Pro chip](/posts/macbook-pro-m3/),
I predicted that I wouldn't need to upgrade my 2019 Intel MacBook for another five years.
It was more than good enough for a personal machine.

A year later, I started running into the limits of what that MacBook could do.
It wasn't great at running local LLMs.
I was coming across software that was no longer compatible with Intel Macs.
And the laptop was starting to feel sluggish.

In April, I ordered the 14-inch MacBook with the M5 Pro chip.
Three days after I placed the order, the Intel MacBook's motherboard died.
What timing!

The work laptop with the M3 Pro is quite similar to the new one for most tasks, although I went up from 36 GB to 64 GB.
The move from the Intel MacBook is the more drastic upgrade, so I'm going to focus on that here.

Since my purchase, Apple has released two more MacBook Pros -
the base M6 MacBook Pro and the OLED touchscreen ones with the M5 chips.
The latter especially is a significant refresh,
but I didn't feel much FOMO with either release.

## Memory

RAM has become significantly more expensive in the past couple of years, but having more memory is important for running local LLMs.
After spending an awful lot of time wondering if I should splurge on the RAM upgrade, I decided to get the 64 GB variant.

64 GB is a sweet spot for being able to run really capable local models like Qwen's 27B dense and 35B MoE.
The cost of the frontier models has fallen enough that running local models doesn't make a lot of sense right now.
That said, I do like having the ability to try out some of the newer open weight models as they are released.

Unfortunately, Apple has bumped up the price of MacBooks since I purchased this one.
This same configuration costs 900 CAD more now.
At today's prices, I'd probably have opted for the 48 GB model.
That could still run a lot of the same models but with a smaller context window.

## AI workloads

The gap between Intel and M-series chips for local LLMs is ridiculous.
For instance, when I tried out Gemma 9B on the Intel MacBook a couple of years ago, it could only generate a painfully slow 5 tokens/s.
The M3 Pro does 23 tokens/s, and the M5 Pro almost doubles it to 41 tokens/s.

The difference is primarily down to the 307 GB/s memory bandwidth on the M5 Pro.
The M3 Pro's 150 GB/s memory bandwidth was actually lower than the 200 GB/s on the M1 Pro.

## Software updates and compatibility

macOS 27, which was released in September, has officially dropped support for the Intel Macs.
They will still receive security updates for a couple of years, but that's it.

And then there's 3rd party software dropping support for Intel.
For instance, I really wanted to try out LM Studio, but there wasn't an Intel version of the app.
Being on Apple silicon means I no longer need to worry about this.

## Screen

I find the 16-inch laptop to be a bit too big for daily use.
I don't mind that on a work machine, but for a personal laptop, the portability of a 14-inch screen is far more valuable.

One dilemma was whether to get the nano texture display.
I checked it out at the Apple Store and found it impressive.
However, I mostly use the laptop indoors without a lot of reflections, so the 225 CAD wasn't worth the bump.

Apple has also released the PROLED XDR - the OLED touchscreen version of this laptop.
An OLED screen is a nice upgrade, but I don't see myself using a touchscreen much on a laptop. 
A 500 CAD bump for a feature I won't use seems excessive.

## Conclusion

If you're on an M-series Mac, there's hardly any reason to upgrade, even from an M1 machine.
The hardware is that good!

But if you're still on an Intel Mac, the jump to Apple silicon is huge.
I thought I could get a few more years out of it, but the end of macOS upgrades, software compatibility issues and sluggishness meant that I was ready to move on.
The M5 Pro was the perfect replacement.

If you don't plan on using local AI models and don't need all that memory bandwidth, the base M6 MacBook Pro is much better value.
Even the largest 32 GB option saves you almost 2,000 CAD compared to the M5 Pro with 64 GB.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Review",
  "name": "Review: MacBook Pro 14-inch (M5 Pro)",
  "itemReviewed": {
    "@type": "Product",
    "name": "MacBook Pro 14-inch (M5 Pro)",
    "brand": {
      "@type": "Brand",
      "name": "Apple"
    },
    "manufacturer": "Apple",
    "description": "14-inch MacBook Pro laptop with M5 Pro chip",
    "category": "Computers & Laptops",
    "aggregateRating": {
      "@type": "AggregateRating",
      "ratingValue": "4.5",
      "reviewCount": "1"
    }
  },
  "reviewRating": {
    "@type": "Rating",
    "ratingValue": "4.5",
    "bestRating": "5"
  },
  "author": {
    "@type": "Person",
    "name": "Nithin Bekal"
  },
  "datePublished": "2026-12-22"
}
</script>

