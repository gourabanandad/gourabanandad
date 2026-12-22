<div align="center">

# Gourabananda Datta

**Computer Science & Engineering Undergraduate · Developer Tools, Backend & Applied ML**

B.Tech in Computer Science & Engineering at Ramkrishna Mahato Government Engineering College  
Purulia, West Bengal, India

<p align="center">
  <a href="mailto:gourabanandadatta@zohomail.in">
    <img src="https://img.shields.io/badge/Email-gourabanandadatta%40zohomail.in-333?style=flat-square&logo=mail.ru&logoColor=white" alt="Email" />
  </a>
  <a href="https://linkedin.com/in/gourabananda-datta-a3521a285" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Gourabananda_Datta-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/gourabanandad">
    <img src="https://img.shields.io/badge/GitHub-gourabanandad-333?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

</div>

---

### About Me

I am a Computer Science & Engineering undergraduate focused on developer tooling, systems programming with C/Python, and applied machine learning utilities. Most of my day-to-day engineering revolves around Python—ranging from AST-level static analysis and CPython native C-extensions to asynchronous APIs with FastAPI and computer vision pipelines.

**Primary focus areas:**
- **Developer Tooling & Diagnostics:** Building deterministic, offline developer utilities like traceback explanation engines and C-accelerated pattern matchers.
- **Systems & Native Extensions:** Authoring native C extensions using the CPython C-API to accelerate computational bottlenecks in Python applications.
- **Document AI & Computer Vision:** Developing services for OCR table extraction and modular pipelines for face detection and embedding extraction.
- **Web Utilities:** Creator of [Real UUID Generator](https://realuuidgenerator.com), a web suite for generating and inspecting UUID versions 1 through 7.

---

### Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🛠️ <a href="https://github.com/gourabanandad/error-translator-cli-v2">Error Translator CLI v2</a></h4>
      <p>
        Offline Python traceback analyzer and exception diagnostics engine. Translates cryptic tracebacks into plain-English explanations with actionable code fixes.
      </p>
      <ul>
        <li>Deterministic rule engine with pre-compiled regex and Python AST traversal to detect typo-based variable/attribute errors.</li>
        <li>Optional native C-extension (<code>fast_matcher</code>) for sub-millisecond rule matching with Python fallback.</li>
        <li>Multi-surface integration: standalone CLI, <code>sys.excepthook</code> automatic handler, FastAPI server, and Jupyter notebook magics.</li>
        <li>Published on PyPI (v3.1.4) with multi-platform CI/CD wheels (Linux/macOS/Windows) and 7 automated test suites.</li>
      </ul>
      <p>
        <code>Python</code> <code>AST</code> <code>C Extension</code> <code>FastAPI</code> <code>Rich</code> <code>PyPI</code>
      </p>
      <p>
        <a href="https://pypi.org/project/error-translator-cli-v2/">
          <img src="https://img.shields.io/pypi/v/error-translator-cli-v2?style=flat-square&logo=pypi&logoColor=white&color=3776AB" alt="PyPI Version" />
        </a>
        <a href="https://gourabanandad.github.io/error-translator-cli-v2/">
          <img src="https://img.shields.io/badge/Docs-MkDocs-blue?style=flat-square" alt="Documentation" />
        </a>
        <a href="https://github.com/gourabanandad/error-translator-cli-v2">
          <img src="https://img.shields.io/github/stars/gourabanandad/error-translator-cli-v2?style=flat-square&color=333" alt="Stars" />
        </a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>⚡ <a href="https://github.com/gourabanandad/pyfastmath">pyfastmath</a></h4>
      <p>
        High-performance mathematical library written in C and exposed to Python as a native CPython C-extension module.
      </p>
      <ul>
        <li>Implements optimized algorithms for GCD, LCM, modular exponentiation, prime verification, combinations, and permutations in C.</li>
        <li>Bypasses standard Python interpreter overhead via the CPython C-API (<code>PyArg_ParseTuple</code>, <code>Py_BuildValue</code>, <code>PyModuleDef</code>).</li>
        <li>Packaged and published on PyPI with automated <code>setup.py</code> build configuration.</li>
      </ul>
      <p>
        <code>C</code> <code>CPython C-API</code> <code>Python</code> <code>PyPI</code> <code>Systems</code>
      </p>
      <p>
        <a href="https://pypi.org/project/pyfastmath/">
          <img src="https://img.shields.io/pypi/v/pyfastmath?style=flat-square&logo=pypi&logoColor=white&color=3776AB" alt="PyPI Version" />
        </a>
        <a href="https://github.com/gourabanandad/pyfastmath">
          <img src="https://img.shields.io/github/stars/gourabanandad/pyfastmath?style=flat-square&color=333" alt="Stars" />
        </a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📊 <a href="https://github.com/gourabanandad/Pix2Table-API">Pix2Table-API</a></h4>
      <p>
        Web-based optical character recognition and table extraction application powered by PaddleOCR.
      </p>
      <ul>
        <li>Parses uploaded document and table images (<code>.png</code>, <code>.jpg</code>, <code>.jpeg</code>) to locate table structures and cell boundaries using PPStructure.</li>
        <li>Converts raw OCR outputs into structured, downloadable <code>CSV</code> and <code>JSON</code> formats for data pipelines and spreadsheets.</li>
        <li>Lightweight FastAPI backend with Jinja2-rendered interactive web interface.</li>
      </ul>
      <p>
        <code>Python</code> <code>FastAPI</code> <code>PaddleOCR</code> <code>BeautifulSoup</code> <code>OpenCV</code>
      </p>
      <p>
        <a href="https://github.com/gourabanandad/Pix2Table-API">
          <img src="https://img.shields.io/github/stars/gourabanandad/Pix2Table-API?style=flat-square&color=333" alt="Stars" />
        </a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>👁️ <a href="https://github.com/gourabanandad/Face-Sort-AI">Face-Sort-AI</a></h4>
      <p>
        Modular face detection and feature embedding pipeline designed to identify and group individuals across photo collections.
      </p>
      <ul>
        <li>Face detection and bounding box alignment using MTCNN with GPU/CPU device dispatch.</li>
        <li>512-dimensional facial embedding generation via InceptionResnetV1 (pretrained on VGGFace2).</li>
        <li>Interface-driven architecture separating detection, feature extraction, and clustering backends.</li>
        <li><em>Status:</em> Core detection and embedding extraction implemented; unsupervised clustering module actively in progress.</li>
      </ul>
      <p>
        <code>Python</code> <code>PyTorch</code> <code>facenet-pytorch</code> <code>OpenCV</code> <code>Deep Learning</code>
      </p>
      <p>
        <a href="https://github.com/gourabanandad/Face-Sort-AI">
          <img src="https://img.shields.io/github/stars/gourabanandad/Face-Sort-AI?style=flat-square&color=333" alt="Stars" />
        </a>
      </p>
    </td>
  </tr>
</table>

---

### Published Packages (PyPI)

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>📦 <a href="https://pypi.org/project/error-translator-cli-v2/">error-translator-cli-v2</a></h4>
      <p>Offline Python traceback analyzer and exception explainer CLI.</p>
      <pre><code>pip install error-translator-cli-v2</code></pre>
      <p>
        <a href="https://pypi.org/project/error-translator-cli-v2/">
          <img src="https://img.shields.io/pypi/v/error-translator-cli-v2?style=flat-square&logo=pypi&logoColor=white&color=3776AB" alt="PyPI Version" />
        </a>
        <a href="https://pepy.tech/projects/error-translator-cli-v2">
          <img src="https://static.pepy.tech/badge/error-translator-cli-v2" alt="Total Downloads" />
        </a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>⚡ <a href="https://pypi.org/project/pyfastmath/">pyfastmath</a></h4>
      <p>CPython native C-extension module for optimized mathematical computations.</p>
      <pre><code>pip install pyfastmath</code></pre>
      <p>
        <a href="https://pypi.org/project/pyfastmath/">
          <img src="https://img.shields.io/pypi/v/pyfastmath?style=flat-square&logo=pypi&logoColor=white&color=3776AB" alt="PyPI Version" />
        </a>
        <a href="https://pepy.tech/projects/pyfastmath">
          <img src="https://static.pepy.tech/badge/pyfastmath" alt="Total Downloads" />
        </a>
      </p>
    </td>
  </tr>
</table>

---

### Technical Skills

| Category | Technologies & Tools |
| :--- | :--- |
| **Languages** | Python (CPython, AST, C-API) · C · Java · JavaScript · SQL · Bash |
| **Backend & Web** | FastAPI · RESTful API Design · Node.js · Uvicorn · Jinja2 |
| **Machine Learning & Vision** | PyTorch · OpenCV · PaddleOCR · scikit-learn · Hugging Face |
| **Databases** | PostgreSQL · MySQL |
| **DevOps & Developer Tools** | Git · GitHub Actions (CI/CD) · Docker · Linux / Shell · PyPI Publishing · MkDocs |

---

### Current Engineering Interests

- **Document AI & Layout Parsing:** Experimenting with hybrid OCR pipelines for extracting complex multi-page tables from degraded documents.
- **Systems & Runtime Performance:** Exploring Rust for high-throughput systems utilities and interop with Python via PyO3.
- **Developer Experience:** Building deterministic offline developer tools with minimal startup latency.

---

### GitHub Overview

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=gourabanandad&show_icons=true&theme=github_dark&hide_border=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=gourabanandad&show_icons=true&theme=default&hide_border=true" />
    <img src="https://github-readme-stats.vercel.app/api?username=gourabanandad&show_icons=true&theme=default&hide_border=true" width="49%" alt="GitHub Stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=gourabanandad&layout=compact&theme=github_dark&hide_border=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=gourabanandad&layout=compact&theme=default&hide_border=true" />
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=gourabanandad&layout=compact&theme=default&hide_border=true" width="40%" alt="Top Languages" />
  </picture>
</div>
