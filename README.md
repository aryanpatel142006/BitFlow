<div align="center">

# BitFlow

<h3>Flip four bits and watch a computer make sense of them.</h3>

<p>An interactive tour of how a CPU reads, calculates with and displays binary numbers.</p>

<p>
<a href="https://bit-flow-ochre.vercel.app"><img src="https://img.shields.io/badge/%E2%96%B6%20%20Live%20demo-1f6feb?style=for-the-badge" alt="Live demo" height="36"></a>
</p>

<p>
<img src="https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61dafb" alt="React">
<img src="https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white" alt="Vite">
<img src="https://img.shields.io/badge/Tailwind_CSS-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white" alt="shadcn/ui">
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel">
</p>

<a href="https://bit-flow-ochre.vercel.app"><img src="docs/images/preview.gif" width="70%" alt="BitFlow: toggling bits in the decoder, the number representations and the ALU"></a>

<sub>
<a href="#what-it-does">What it does</a> &nbsp;·&nbsp;
<a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
<a href="#how-it-works">How it works</a> &nbsp;·&nbsp;
<a href="#run-it">Run it</a>
</sub>

</div>

<br>


## Why

Two's complement, overflow and 7-segment decoders are usually taught as separate tables to memorize. BitFlow puts them in
one place where you can flip a bit and see every interpretation change at once.

## What it does

1. **7-segment decoder.** Toggle four bits and the LED digit lights up, with the decimal and hexadecimal values beside it.
   Click any of the 16 small digits to load its bit pattern.
2. **Binary representation.** Shows the same four bits as unsigned, sign-magnitude, 1's complement, 2's complement and
   hexadecimal, with the working for each.
3. **4-bit ALU.** Adds or subtracts two inputs in unsigned or signed mode, flags overflow, and sends the result to the
   same 7-segment display.

## Screenshots

| 7-segment decoder | Binary representation |
|---|---|
| ![Decoder tab showing 1010 as the letter A](docs/images/decoder.webp) | ![Representation tab showing 1011 read five different ways](docs/images/representation.webp) |
| **ALU: 7 + 5 overflows in signed mode** | |
| ![ALU tab: 0111 + 0101 = 1100, which reads as -4, with the overflow flag on](docs/images/alu.webp) | |

## How it works

![Four bits are interpreted, passed through the ALU and decoded onto a 7-segment display](docs/images/how-it-works.svg)

The ALU example in the screenshot is the interesting case. In signed mode, 7 + 5 should be 12, but four bits in 2's
complement only reach 7. The pattern `1100` comes out, which reads as -4, so the overflow flag turns on.

## Run it

Needs Node.js 20.19+ or 22.12+.

```bash
git clone https://github.com/aryanpatel142006/BitFlow.git
cd BitFlow
npm install
npm run dev        # http://localhost:5173
```

## Project structure

```
BitFlow/src/
├── Tab-7-seg-Decoder.jsx     decoder tab
├── Tab-Binary-Rep.jsx        number representation tab
├── Tab-ALU.jsx               adder, subtractor and flags
├── main-contnent.jsx         the three tabs
└── components/
    ├── BinaryInput.jsx           the clickable bits
    ├── BinaryRepresentation.jsx  the five interpretations
    ├── SevenSegmentDisplay.jsx   segment truth table and SVG digit
    └── ui/                       shadcn/ui components
```
