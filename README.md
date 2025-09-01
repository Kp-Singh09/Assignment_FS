# FindScan - Bollinger Bands Charting Platform

FindScan is a modern, interactive web application for financial technical analysis, featuring a production-ready Bollinger Bands indicator. It is built with Next.js, TypeScript, and the KLineCharts library, offering a clean and responsive user experience inspired by professional platforms like TradingView.

<img src="public/screenshots/Chart.png" alt="FindScan Chart Screenshot" width="800"/>

## ✅ Core Features

* **Interactive Candlestick Chart**: Renders OHLCV data with smooth panning and zooming.
* **Customizable Bollinger Bands Indicator**:
    * **Calculation Inputs**: Adjust `Length`, `Source` (Close, Open, High, Low), `StdDev Multiplier`, and `Offset`.
    * **Advanced Styling**: Full control over the visibility, color, line width, and line style (solid/dashed) for each of the three bands.
    * **Background Fill**: Toggle and adjust the opacity of the area between the upper and lower bands.
* **Real-time Updates**: All settings changes are reflected instantly on the chart without a page refresh.
* **TradingView-Style UI**: A clean, intuitive, and responsive settings modal with separate tabs for "Inputs" and "Style".

<img src="public/screenshots/Setting1.png" alt="Settings Inputs Screenshot" width="400"/> <img src="public/screenshots/Setting2.png" alt="Settings Style Screenshot" width="400"/>

## 🛠️ Technology Stack

* **Framework**: Next.js & React
* **Language**: TypeScript
* **Charting Library**: KLineCharts
* **Styling**: Tailwind CSS
* **UI Components**: shadcn/ui (using Radix UI primitives)

## 🚀 Getting Started

Follow these instructions to get the project running on your local machine.

### **Prerequisites**

* Node.js
* npm (or another package manager like Yarn or pnpm)

### **Installation & Setup**

1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    cd findscan
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Run the development server:**
    ```bash
    npm run dev
    ```

4.  **Open your browser** and navigate to `http://localhost:3000`.

## 🔬 Formulas and Technical Notes

The Bollinger Bands are calculated using the following formulas:

* **Basis (Middle Band)** = Simple Moving Average (SMA) of the source price over the specified length.
* **Standard Deviation (StdDev)** = The application uses the **sample standard deviation** (*N*−1) for calculations, which is consistent with most professional trading platforms.
* **Upper Band** = Basis + (StdDev Multiplier × StdDev)
* **Lower Band** = Basis - (StdDev Multiplier × StdDev)

The calculation logic is isolated in `src/lib/indicators/computeBollingerBands.ts` for modularity and clarity.

### Trade-offs and Design Decisions

* **Chart Re-initialization**: For simplicity and to guarantee a clean state, the chart is currently re-initialized on every settings change. A future performance enhancement would be to use the `overrideIndicator` API from `klinecharts` to update the indicator in place, providing an even smoother user experience.