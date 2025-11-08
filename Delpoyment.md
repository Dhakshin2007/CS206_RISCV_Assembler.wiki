# 🌐 Web Version and Deployment

The web version provides a browser interface for the RISC-V assembler.

---

## 🧩 Structure
```
Project_Web/
├── Assembler.cpp
├── main.cpp
├── server.js
├── public/
│   ├── index.html
│   ├── script.js
│   └── style.css
```

---

## ⚙️ Workflow
1. User inputs assembly code via web form.
2. Code sent via `/assemble` API (Express route).
3. `server.js` spawns `assembler_runtime` process.
4. Output is streamed back to the browser.

---

## 🚀 Deployment
- **Platform:** Render  
- **Build Command:**
  ```bash
  npm install && g++ -std=c++17 -O2 Assembler.cpp main.cpp -o assembler_runtime
  ```
- **Start Command:**
  ```bash
  node server.js
  ```

---

## ⚠️ Caution
Only partial assembler functionality is currently live.  
This deployment demonstrates the *integration and cloud execution* pipeline.
