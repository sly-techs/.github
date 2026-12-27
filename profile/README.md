<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="sly-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="sly-logo-light.svg">
    <img alt="Sly Technologies" src="sly-logo-light.svg" width="300">
  </picture>
</p>

<h1 align="center">Sly Technologies</h1>

<p align="center"><b>High-performance packet capture and network analytics.</b><br>
SDKs for developers who build on network traffic.</p>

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

### SlyPcap

**SlyPcap** is a libpcap/Npcap wrapper. It succeeds jNetPcap, the legacy line.

- A focused API for applications that capture through libpcap or Npcap.
- The Java wrapper is SlyPcap for Java.

### Java support

For both SlyWorks for Java and SlyPcap for Java, Java 25 LTS is the minimum for commercial support. Both are backward-compatible to Java 22.

## Get started

1. Visit **[slytechs.com](https://slytechs.com)** for product information and documentation.
2. Choose the SDK that fits your work: SlyWorks for multi-backend capture and protocol processing, or SlyPcap for a libpcap/Npcap wrapper.
3. Questions, evaluations or commercial support: [email protected](mailto:info@slytechs.com).

---

<p align="center">
<a href="https://slytechs.com">slytechs.com</a> &nbsp;·&nbsp; <a href="mailto:info@slytechs.com">info@slytechs.com</a>
</p>

<sub>

libpcap is developed by The Tcpdump Group; Npcap is a product of the Nmap Project.

© 2026 Sly Technologies Inc. All rights reserved.

</sub>
