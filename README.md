# 🌐 NexusView-Project

NexusView-Project is a Python package that allows you to **render any website or YouTube video directly inside a Jupyter Notebook (`.ipynb`)**.
It helps keep external references, tutorials, and demos inside notebooks without switching tabs.

---

## ✨ Features

- 🌍 Render any public website inside Jupyter Notebook
- ▶️ Embed YouTube videos seamlessly
- 📓 Works with Jupyter Notebook and JupyterLab
- ⚡ Simple, lightweight, and easy to use
- 🧩 Ideal for demos, tutorials, and data science notebooks

---

## 📦 Installation

Install the package from PyPI:

```bash
pip install NexusView-Project
```

---

## 🚀 Usage

### Render a Website

```python
from nexusview import render_website

render_website("https://www.wikipedia.org")
```

---

### Render a YouTube Video

```python
from nexusview import render_youtube

render_youtube("https://www.youtube.com/watch?v=dQw4w9WgXcQ")
```

You can also pass the YouTube video ID:

```python
render_youtube("dQw4w9WgXcQ")
```

---

## 🛠 How It Works

NexusView-Project uses IPython display utilities and iframe embedding to render web content directly inside notebooks.

---

## 📌 Use Cases

- Data Science & ML notebooks
- Educational tutorials
- Research and analysis reports
- Interactive demos

---

## ⚠️ Limitations

- Some websites block iframe embedding
- Authentication-based websites are not supported
- YouTube embedding depends on regional restrictions

---

## 🧪 Supported Environments

- Jupyter Notebook ✅
- JupyterLab ✅
- VS Code Notebooks ✅
- Google Colab ⚠️ (limited support)

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

## 📄 License

MIT License

---

## 👩‍💻 Author

Alka Singh