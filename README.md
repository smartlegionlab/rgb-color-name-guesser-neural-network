# rgb-color-name-guesser-neural-network

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/smartlegionlab/rgb-color-name-guesser-neural-network)](https://github.com/smartlegionlab/rgb-color-name-guesser-neural-network/releases)
![GitHub top language](https://img.shields.io/github/languages/top/smartlegionlab/rgb-color-name-guesser-neural-network)
[![GitHub](https://img.shields.io/github/license/smartlegionlab/rgb-color-name-guesser-neural-network)](https://github.com/smartlegionlab/rgb-color-name-guesser-neural-network/blob/master/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/smartlegionlab/rgb-color-name-guesser-neural-network?style=social)](https://github.com/smartlegionlab/rgb-color-name-guesser-neural-network/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/smartlegionlab/rgb-color-name-guesser-neural-network?style=social)](https://github.com/smartlegionlab/rgb-color-name-guesser-neural-network/network/members)
![Neural Network](https://img.shields.io/badge/neural%20network-MLP-00d2ff)
![From Scratch](https://img.shields.io/badge/from%20scratch-100%25-4fc3f7)
![Pure JavaScript](https://img.shields.io/badge/pure%20JavaScript-ES6-f7df1e)
![Backprop](https://img.shields.io/badge/backpropagation-momentum%20%2F%20Adam-ff5252)
![SGD / Adam](https://img.shields.io/badge/optimizers-SGD%20%2F%20Adam-ff7043)
![Color Classes](https://img.shields.io/badge/colors-12%20classes-ffb74d)
![Live Visualization](https://img.shields.io/badge/live%20visualization-orbs%20%2B%20bars-b388ff)
![Model Export](https://img.shields.io/badge/model-export%20%2F%20import-00c853)

An interactive **RGB Color Name Guesser** - a from-scratch multilayer perceptron in pure JavaScript that learns to name any RGB color across 12 color classes live in your browser.

---

## Overview

This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, weight updates with gradient descent. Mix R, G and B with the sliders and the network names the color with a confidence percentage. The dataset is synthetic and consistently labeled, so it reliably trains to ~100% and freezes automatically.

---

## Feature summary

- **Networks trained from scratch** in plain JavaScript (sigmoid activation, backpropagation, mini-batch SGD with momentum or Adam).
- **3 → 12 outputs** - normalized R, G, B inputs into 12 color classes (red, orange, yellow, green, cyan, blue, purple, pink, brown, gray, black, white).
- **Live prediction** - move the R, G, B sliders; confidence bars show the guess per color.
- **Synthetic dataset** - generated on load (~2,000 colors), tight clusters around prototype RGB colors; **Auto-gen** regenerates it.
- **Teach it yourself** - pick a color chip and press **+ Save Sample**.
- **Auto-stop** - training freezes at ~100% accuracy (best-weights plateau).
- **Live visualization** - neuron orbs, weight synapses, a color swatch watch and per-color confidence bars.
- **Model persistence** - export / import the trained brain as a JSON file.
- **Responsive layout** - 3-column panels on desktop/landscape, single column in portrait.
- **Built-in Help and About** dialogs.

---

## Getting started

### Run with a local server

The application is split into an HTML file, a stylesheet and a script, so **opening the HTML file directly by double-click will not work** - serve the folder over HTTP:

```bash
python -m http.server 8000
```

then open [http://localhost:8000](http://localhost:8000). Any static server works (for example `npx serve` or a GitHub Pages deployment). No build step, no package manager, and no internet connection is required.

### How to use

1. The dataset is generated automatically on load (~1,900 colors across 12 classes).
2. Move the **R, G, B** sliders - the network guesses the color name with a confidence percentage.
3. Press **Auto-gen** to regenerate the dataset and **Start Training** to train.
4. Watch the **loss curve** fall and the **accuracy** rise in panel 3.
5. Teach the network yourself: pick a color chip below the sliders, then press **+ Save Sample**.
6. **Random** throws a random color; try colors that sit between classes (teal, lime, navy).
7. **Export / Import** saves and loads the trained brain as a JSON file.

---

## Architecture

- **Network**: 3 inputs (normalized R, G, B) → hidden neurons → 12 softmax outputs, one per color class.
- **Loss**: cross-entropy with softmax, trained by mini-batch SGD with momentum (default) or Adam.
- **Dataset**: synthetic - thousands of samples labeled by a deterministic color rule, so the classes are fuzzy but consistent - exactly what makes color naming interesting for a small network.

Learn color naming the way you learned colors as a child: from many examples. Trained brains can be saved and loaded as JSON.

---

## License

This project is licensed under the **BSD 3-Clause License** - see [LICENSE](LICENSE).

---

**Author:** Alexander Suvorov · **Repository:** [github.com/smartlegionlab/rgb-color-name-guesser-neural-network](https://github.com/smartlegionlab/rgb-color-name-guesser-neural-network)

