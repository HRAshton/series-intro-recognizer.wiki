# HRAshton / SeriesIntroRecognizer

`SeriesIntroRecognizer` detects repeated intro/outro segments across a series using GPU-accelerated audio correlation.

---

## 📘 Quick Links

- [[Installation]]
- [[Configuration]]
- [[Architecture]]
- [[AlgorithmFlow]]
- [[GPUProcessing]]
- [[Examples]]
- [[FAQ]]

---

## 🧠 Overview

The recognizer compares multiple episodes, identifies repeating correlated segments, and outputs start–end timestamps marking shared intros or outros.

```mermaid
flowchart TD
A[Audio Files] --> B[GPU Normalization]
B --> C[Async + Sync Correlation]
C --> D[Offset Clustering]
D --> E[Interval Refinement]
E --> F[Final Output Intervals]
```

---

## 🔍 Chart Block Descriptions

| Block | Description |
|--------|-------------|
| **Audio Files** | Entry point for the process. Audio is loaded from `.wav` files or raw NumPy arrays. Files may specify an offset and duration to restrict analysis to a target portion. Every file is resampled to the configured rate (`cfg.rate`) and converted to mono for consistent processing. |
| **GPU Normalization** | Each waveform is normalized on the GPU using CuPy arrays. The signal is centered to zero mean and scaled to uniform amplitude to remove volume bias. Normalization also precomputes norms, allowing fast correlation during later stages. |
| **Async + Sync Correlation** | Two-step correlation process that detects repeating audio patterns. The asynchronous pass performs a coarse global scan for likely matches, while the synchronous pass refines alignment near those peaks with higher precision (`cfg.precision_secs`). This combination detects shared intros or outros even if episode start times differ. |
| **Offset Clustering** | Aggregates all strong correlation offsets using KMeans clustering. This identifies the dominant offset values that appear across multiple episode comparisons, filtering random or weak matches. The resulting cluster centers represent consistent intro positions. |
| **Interval Refinement** | Refines detected correlated segments. Short gaps below `cfg.offset_searcher_sequential_secs` are merged, while overly long or edge-skewed intervals are trimmed. This produces smooth, realistic intro/outro regions that match actual content transitions. |
| **Final Output Intervals** | Produces the final list of `(start, end)` timestamps for recurring segments. These represent the recognized intros or outros across the analyzed series. |

---

## ⚙️ Key Features

- Full GPU acceleration via CuPy  
- Adjustable segment detection parameters  
- Works with `.wav` or raw NumPy arrays  
- Clustering-based offset estimation  
- Configurable precision and correlation windows
