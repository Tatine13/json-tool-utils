# JSON Tool Utils

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Node.js](https://img.shields.io/badge/node-%3E%3D16.0.0-green)
![Status](https://img.shields.io/badge/status-stable-success)

**JSON Tool Utils** is a robust collection of JavaScript/Node.js utilities for manipulating, validating, and streaming large JSON files efficiently. Ideal for processing datasets that exceed available memory.

## 🚀 Features

- **Stream Processing**: Handle GB-sized JSON files with minimal RAM usage.
- **Deep Merge**: Smart recursive merging of JSON objects.
- **Schema Validation**: Lightweight schema checking.
- **Path Extraction**: Extract specific values using dot-notation paths.

## 📦 Installation

```bash
npm install json-tool-utils
```

## 💻 Usage

```javascript
const { JsonStream, deepMerge } = require('json-tool-utils');

// Deep Merge Example
const configA = { server: { port: 8080 } };
const configB = { server: { host: 'localhost' } };
const merged = deepMerge(configA, configB);

// Stream Processing
const stream = new JsonStream('./large-dataset.json');
stream.on('data', (item) => {
    console.log('Processed item:', item.id);
});
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
