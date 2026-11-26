# Calculator v.2

<img src="IMG_20260701_020257_462.jpg" width="200" alt="Calculator v.2 emblem">

> From calculations to mathematical visualization.

| Project Information | Details |
|---|---|
| Project ID | NS-003 |
| Direction | Infotech |
| Development Phase | Phase I |
| Version | v1.0 |
| Platform | Windows / Python |
| Status | Legacy |

> [![CI](https://github.com/NebulaStack-prog/Calculator-v.2/actions/workflows/ci.yml/badge.svg)](https://github.com/NebulaStack-prog/Calculator-v.2/actions/workflows/ci.yml)

## 📖 Overview

Calculator v.2 is an extended version of the original NESTIMS calculator, combining mathematical operations with graphical visualization.

Built upon Calculator v.1, the project introduces graph plotting, an improved interface and additional mathematical tools.

## ✨ Features

- Arithmetic and scientific calculations
- Number theory operations
- Linear and quadratic equation solving
- Trigonometric functions
- Function and equation plotting
- Linear, quadratic and hyperbolic graphs
- Trigonometric graphs
- Circles and absolute-value graphs
- Implicit heart-shaped curve
- Persistent calculation history
- Formula previews and dynamic input fields

## 🛠 Technology Stack

Python, Tkinter, NumPy, Matplotlib and JSON.

## 📦 Installation

- Download the Windows executable from [GitHub Releases](https://github.com/NebulaStack-prog/Calculator-v.2/releases/tag/v1.0).

- Or run with Python: [Original source code](Calculator_v.2.py). Requires Tkinter, NumPy and Matplotlib (`python -m pip install numpy matplotlib`).

## 📷 Screenshots

![Calculator interface](Calc_v.2_1.png)

![Calculator screenshot](Calc_v.2_2.png)

![Graph visualization](Calc_v.2_3.png)

![Graph example](Calc_v.2_4.png)

![Additional screenshot](Calc_v.2_5.png)

## 📄 Documentation

- [Russian documentation](Calculator_v.2_RU.md)
- [English documentation](Calculator_v.2_EN.md)
- [Original source code](Calculator_v.2.py)

## 🧪 Testing

```bash
python -m unittest discover -s tests -v
```

The tests cover mathematical methods without opening the GUI. A known legacy tangent-domain bug at angles such as 270 degrees is marked as an expected failure. GUI behavior and graph rendering are not covered.

## 📊 Project Status

Calculator v.2 is preserved as a historical release of NESTIMS Phase I, documenting the transition from numerical calculations to mathematical visualization.

## 🔗 Related Projects

- [Calculator v.1](https://github.com/NebulaStack-prog/Calculator-v.1)
- [Calculator v.3](https://github.com/NebulaStack-prog/Calculator-v.3)
- [Calculator v.4](https://github.com/NebulaStack-prog/Calculator-v.4)

## 🌐 Explore NESTIMS

[HELLO-USER](https://github.com/NebulaStack-prog/HELLO-USER) · [Infotech](https://github.com/NebulaStack-prog/NebulaStack-Infotech)

---

**NESTIMS · Est. 2025**

© NESTIMS
