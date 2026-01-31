# Browser-Based Image Editor

A lightweight **browser-based image editor** built using **HTML, CSS, and Vanilla JavaScript**. This project allows users to upload an image, apply real-time filters using sliders, use predefined presets, reset changes, and download the edited image — all directly in the browser using the **HTML5 Canvas API**.

---

## ✨ Features

- 📂 Upload images directly from your device
- 🎚️ Real-time filter controls using sliders
- 🎨 Supported filters:
  - Brightness
  - Contrast
  - Saturation
  - Hue Rotation
  - Blur
  - Grayscale
  - Sepia
  - Opacity
  - Invert
- 🎛️ One-click **preset filters**:
  - Drama
  - Vintage
  - Old School
  - Noir
  - Warm
  - Cool
  - Cinematic
  - Soft
  - Pop
  - Cyberpunk
- 🔄 Reset all filters to default
- 💾 Download the edited image as PNG
- ⚡ Fully client-side (no backend required)

---

## 🛠️ Technologies Used

- **HTML5** – Structure
- **CSS3** – Styling & layout
- **JavaScript (Vanilla)** – Logic & interactivity
- **HTML5 Canvas API** – Image rendering & filter application
- **Remix Icon** – Icons

---

## 📁 Project Structure

```
image-editor/
│
├── index.html        # Main HTML file
├── style.css         # Main styling
├── theme.css         # Theme variables
├── script.js         # JavaScript logic
└── README.md         # Project documentation
```

---

## 🚀 How It Works

1. User selects an image using the **Choose Image** button.
2. Image is rendered on an HTML `<canvas>`.
3. Filter sliders update values stored in a JavaScript `filters` object.
4. Filters are applied using `canvasContext.filter`.
5. Presets instantly update multiple filters at once.
6. The edited image can be downloaded as a PNG file.

---

## 🎚️ Filters Object Structure

```js
filters = {
  brightness: { value: 100, min: 0, max: 200, unit: "%" },
  contrast: { value: 100, min: 0, max: 200, unit: "%" },
  saturation: { value: 100, min: 0, max: 200, unit: "%" },
  hueRotation: { value: 0, min: 0, max: 360, unit: "deg" },
  blur: { value: 0, min: 0, max: 20, unit: "px" },
  grayscale: { value: 0, min: 0, max: 100, unit: "%" },
  sepia: { value: 0, min: 0, max: 100, unit: "%" },
  opacity: { value: 100, min: 0, max: 100, unit: "%" },
  invert: { value: 0, min: 0, max: 100, unit: "%" }
};
```

---

## 🎨 Presets

Presets are predefined combinations of filter values applied with one click.

---

## 📥 Download Feature

The **Download** button converts the canvas to a PNG image using:

```js
canvas.toDataURL()
```

---

## 🧪 Known Limitations

- Large images may impact performance
- No undo/redo support
- Works best on modern browsers

---

## 🔮 Future Enhancements

- Crop & rotate tools
- Undo / redo functionality
- Custom preset saving
- Mobile responsiveness improvements

---


