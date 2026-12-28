<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="banner-light.svg">
  <img alt="Sly Technologies: high-performance packet capture and network analytics" src="banner-light.svg" width="100%">
</picture>

---

## Who we are

Sly Technologies builds software for capturing, decoding and analyzing network packets. Our roots go back to jNetPcap, first released in 2007, which has more than 1M installs historically on its original SourceForge repository. Today we build that experience forward as two SDK families, **SlyWorks** and **SlyPcap**.

We write for engineers. Our SDKs are built native C/C++ first, with language wrappers on top, so the same capture and protocol logic is available wherever your application runs.

## Our SDKs

### SlyWorks

**SlyWorks** is our multi-backend packet capture SDK, built for capturing packets and processing network protocols. It succeeds jNetWorks.

- One consistent API across capture backends, so your code is not tied to a single capture path.
- A shared native C/C++ core, with wrappers for Java, Python and Rust. The name is the same in every language: SlyWorks for Java, SlyWorks for Python and SlyWorks for Rust.
- **Protocol packs** that add protocol decoding on top of SlyWorks.

👉 **[slyworks-examples](https://github.com/sly-techs/slyworks-examples)**: sample code to get you capturing with SlyWorks.

### SlyPcap

**SlyPcap** is a libpcap/Npcap wrapper. It succeeds jNetPcap, the legacy line.

- A focused API for applications that capture through libpcap or Npcap.
- The Java wrapper is SlyPcap for Java.

👉 **[slypcap-examples](https://github.com/sly-techs/slypcap-examples)**: sample code to get you capturing with SlyPcap.

### Java support

For both SlyWorks for Java and SlyPcap for Java, Java 25 LTS is the minimum for commercial support. Both are backward-compatible to Java 22.

## Open source, with commercial terms when you need them

SlyWorks, SlyPcap and the protocol packs are open source under the **[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)**. Use them, modify them and ship them, including in commercial products, free of charge. There are no license keys and no activation.

When your business runs on them in production, a **Sly Technologies Commercial License** adds:

- Technical support and maintenance, with response targets that scale by tier
- Commercial license terms alongside Apache 2.0
- Included developer hours with our engineering team
- OEM terms for building the SDKs into products you deliver to your own customers

It's the same code, with nothing locked away. Commercial licenses come in **Standard**, **Pro** and **Enterprise** tiers, sized to your organization. [Contact us](mailto:info@slytechs.com) for a quote.

## Get started

1. Read the documentation at **[docs.slytechs.com](https://docs.slytechs.com)**.
2. Choose the SDK that fits your work: SlyWorks for multi-backend capture and protocol processing, or SlyPcap for a libpcap/Npcap wrapper.
3. Clone the examples: [slyworks-examples](https://github.com/sly-techs/slyworks-examples) or [slypcap-examples](https://github.com/sly-techs/slypcap-examples).
4. Community questions go to GitHub Issues on each project. For evaluations, commercial licenses or support, write to [email protected](mailto:info@slytechs.com).

---

<p align="center">
<a href="https://slytechs.com">slytechs.com</a> &nbsp;·&nbsp; <a href="https://docs.slytechs.com">docs.slytechs.com</a> &nbsp;·&nbsp; <a href="mailto:info@slytechs.com">info@slytechs.com</a>
</p>

<sub>

libpcap is developed by The Tcpdump Group; Npcap is a product of the Nmap Project.

© 2026 Sly Technologies Inc. All rights reserved.

</sub>
