# Zabuton Container Pack - Wiki

Welcome to the Zabuton Container Pack wiki.

**[日本語版 / Japanese](Home_JP)**

## Pages

- [Installation](Installation)
- [Source Generator Guide](Source-Generator-Guide)
- [Runtime Containers](Runtime-Containers)
- [API Reference](API-Reference)
- [Performance](Performance)

## Overview

Zabuton Container Pack provides two categories of tools:

1. **Source Generator** — Automatically generates high-performance, zero-allocation containers from `[ContainerSetting]` attribute. Uses SoA (Structure of Arrays) memory layout with `UnsafeList<T>` for cache-friendly sequential access.

2. **Runtime Containers** — 21 ready-to-use containers for common game development patterns: spatial hashing, priority pools, cooldown tracking, timed data, state machines, sparse sets, weighted sampling, hit deduplication, stackable effects, and more.
