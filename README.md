# Numerical Analysis Course Notes

## درس آنالیز عددی

![Persian LaTeX Document](https://img.shields.io/badge/Language-Persian-blue) ![LaTeX](https://img.shields.io/badge/Made%20with-LaTeX-1f425f.svg)

Comprehensive course notes for Numerical Analysis (آنالیز عددی) written in Persian using LaTeX. This repository contains detailed mathematical content covering fundamental topics in numerical analysis.

## Course Information

- **Course**: Numerical Analysis (آنالیز عددی)
- **University**: Amirkabir University of Technology (دانشگاه صنعتی امیرکبیر)
- **Faculty**: Mathematics and Computer Science (دانشکده ریاضی و علوم کامپیوتر)
- **Semester**: Fall 1404 (پاییز 1404)

## Table of Contents

The course is structured into 9 comprehensive chapters:

1. **Norms** (نرم‌ها) - Vector and matrix norms, p-norms, properties and applications
2. **QR Decomposition** (تجزیه QR) - QR factorization using Householder matrices
3. **Iterative Methods** (روش‌های تکراری) - Iterative solutions for linear systems
4. **Eigenvalues** (مقدار ویژه) - Eigenvalue computation methods and algorithms
5. **SVD** (تجزیه مقدار منفرد) - Singular Value Decomposition theory and applications
6. **Least Squares** (کمترین مربعات) - Linear and nonlinear least squares problems
7. **Differential Equations - Initial Value Problem** (معادلات دیفرانسیل - مسئله مقدار اولیه)
8. **Differential Equations - Boundary Value Problem** (معادلات دیفرانسیل - مسئله مرزی)  
9. **Partial Differential Equations** (معادلات دیفرانسیل جزئی)

## Repository Structure

```text
├── README.md                          # This file
├── .gitignore                         # Git ignore file for LaTeX
└── latex-document/                    # Main LaTeX document directory
    ├── main.tex                       # Main LaTeX file
    ├── template.tex                   # Document template and styling
    ├── main.aux                       # LaTeX auxiliary file
    ├── main.toc                       # Table of contents
    ├── _minted-main/                  # Minted code highlighting cache
    ├── Chapters/                      # Individual chapter files
    │   ├── 1-Norms.tex               # Chapter 1: Norms
    │   ├── 2-QR.tex                  # Chapter 2: QR Decomposition
    │   ├── 3-IterativeMethods.tex    # Chapter 3: Iterative Methods
    │   ├── 4-Eigenvalues.tex         # Chapter 4: Eigenvalues
    │   ├── 5-SVD.tex                 # Chapter 5: SVD
    │   ├── 6-LeastSquares.tex        # Chapter 6: Least Squares
    │   ├── 7-Differential-Equations-Initial-Value-Problem.tex
    │   ├── 8-Differential-Equations-Border.tex
    │   └── 9-Partial-Differential-Equations.tex
    ├── fonts/                         # Custom Persian fonts
    └── images/                        # Document images
        ├── logo-fa.png               # Persian university logo
        └── logo-en.png               # English university logo
```

## Document Features

- **Persian Language Support**: Full RTL (Right-to-Left) text support using XePersian
- **Mathematical Notation**: Comprehensive mathematical expressions and formulas
- **Custom Styling**: Colored boxes for definitions, theorems, and exercises
- **Professional Layout**: Academic document formatting with proper headers and footers
- **Code Highlighting**: Support for code snippets using Minted package

## Prerequisites

To compile this document, you need:

### Required LaTeX Packages

- `xepersian` - Persian language support
- `amsmath`, `amsfonts` - Mathematical typesetting
- `tcolorbox` - Colored boxes and advanced layouts
- `minted` - Code syntax highlighting
- `graphicx`, `float` - Image handling
- `tikz` - Drawing and diagrams
- `hyperref` - PDF hyperlinks
- `geometry` - Page layout control

## Font Configuration

The document uses custom Persian fonts:

- **Primary Font**: Estedad (with multiple weights)
- **Alternative**: B Zar
- **Latin Text**: Times New Roman

Fonts are included in the `fonts/` directory and automatically loaded by the template.

## Contributing

This is an educational resource. If you find errors or have suggestions for improvements:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

Please ensure:

- Mathematical accuracy
- Proper Persian typography
- Consistent formatting
- Clear documentation of changes


---

**Note**: This document is written in Persian (Farsi) and requires appropriate fonts and LaTeX packages for proper rendering. The mathematical content follows international notation standards while maintaining Persian academic writing conventions.