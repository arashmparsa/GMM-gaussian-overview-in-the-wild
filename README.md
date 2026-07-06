# Gaussian Mixture Models in the Wild

### ▶ [**View the live site →**](https://arashmparsa.github.io/GMM-gaussian-overview-in-the-wild/)

> **Note:** the `.html` files in this repo are *source code*. GitHub shows them as raw text, which looks unstyled. To see the actual rendered, styled pages — animated hero, light/dark theme, copy-to-clipboard code — open the **live site** link above.

A small, self-contained field guide to one model — the **Gaussian Mixture Model (GMM)** — across two very different habitats, each with cited, runnable Python.

The idea that ties it together: *fit a GMM on normal data only; every new point gets a log-likelihood; the ones in the tail are your anomalies. The multiple components capture the fact that "normal" is rarely a single blob.*

## Pages (live — click to view rendered)

| Page | What it covers |
|------|----------------|
| **[Overview ↗](https://arashmparsa.github.io/GMM-gaussian-overview-in-the-wild/)** | What a GMM is, with a live density plot (three components summing to one mixture), and links to the two case studies. |
| **[Leak detection ↗](https://arashmparsa.github.io/GMM-gaussian-overview-in-the-wild/leak-detection.html)** | Can a GMM do binary leak/no-leak detection in water networks? Three cited approaches + the Bernoulli-mixture fix for genuinely binary inputs. |
| **[Voice / speech ML ↗](https://arashmparsa.github.io/GMM-gaussian-overview-in-the-wild/voice-ml.html)** | From the classic speech GMM (a speaker *was* a GMM) to Whisper ASR to an Isolation Forest sharing the same MFCC front-end. |

_(The links above open the styled pages on GitHub Pages. The raw `index.html`, `leak-detection.html`, and `voice-ml.html` files in this repo are their source.)_

## Design

Each page is a single, dependency-free HTML file:

- **Self-contained** — no CDN, no build step, no external fonts or scripts. Open any file directly in a browser.
- **Light/dark aware** — follows your system theme via `prefers-color-scheme`.
- **Print to PDF** — the case-study pages carry `@media print` rules that pin a light palette, wrap long code lines, and avoid slicing code blocks across pages.
- **Copy buttons** on every code block; hero canvases (spectrogram, GMM density) respect `prefers-reduced-motion`.

## References

Citations are embedded in each page and consolidated in their References sections — Reynolds &amp; Rose (1995) for the GMM speaker model, Radford et al. (2023) for Whisper, Baevski et al. (2020) for wav2vec 2.0, Liu, Ting &amp; Zhou (2008) for Isolation Forest, Yan &amp; Huang (2023) for GMM leak detection, and McFee et al. (2015) for librosa. Verify DOIs before formal use.
