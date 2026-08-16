# redecod 🔍

**redecod** es un detector y decodificador recursivo de codificaciones y cifrados para la terminal. Diseñado para tareas de ciberseguridad, resolución de retos CTF y pentesting.

Si tienes una cadena fuertemente ofuscada en múltiples capas (ej. `Base64 -> URL Encode -> Base64 -> Hex`), **redecod** explorará automáticamente las rutas de decodificación utilizando un motor BFS con scoring heurístico para encontrar el texto en claro.

---

## ⚡ Características

- **Detección y decodificación recursiva (BFS):** Encuentra automáticamente cadenas de múltiples capas de codificación.
- **Scoring inteligente:** Analiza entropía, caracteres legibles, palabras comunes y penalizaciones de patrones codificados.
- **Top de iteraciones más probables:** Si la cadena está cifrada o no puede resolverse al 100%, muestra las mejores hipótesis ordenadas por confianza.
- **Salida amigable & Scripting:** Salida enriquecida con cajas de colores en terminal y flag `-q` para pipelines (`redecod -q "..." | jq`).
- **Soporte de Stdin:** Permite recibir datos de pipes (`echo "..." | redecod`).

---

## 🧰 Codificaciones y Cifrados Soportados (30+)

| Categoría | Métodos Soportados |
| :--- | :--- |
| **Bases** | Base64, Base64 (URL-safe), Base32, Base32 Hex, Base85, Base58, Base62, Base45, Base16 |
| **Numéricos** | Hex, Hex (separado por espacios o dos puntos), Octal, Octal continuo, Binario (8-bit), ASCII Decimal |
| **Web & Entidades** | URL Encode (`%XX`), URL Encode (`+`), HTML Entities (`&amp;`), XML Entities (`&#x...;`), Quoted-Printable |
| **Escapes** | Unicode (`\uXXXX`), Hex escapes (`\xXX`), Punycode (`xn--`) |
| **Cifrados clásicos** | ROT13, ROT47, Atbash, Cifrado César (prueba las 25 rotaciones y selecciona la óptima) |
| **Especiales** | Código Morse, Decodificación de Payload JWT, Reverse string |

---

## 🚀 Instalación Rápida

### Requisitos
- Python >= 3.10
- Librería `rich`

```bash
pip install rich
```

### Instalar el ejecutable en tu sistema

```bash
git clone https://github.com/TU_USUARIO/redecod.git
cd redecod
chmod +x redecod
mkdir -p ~/.local/bin
ln -sf "$(pwd)/redecod" ~/.local/bin/redecod
```

> Asegúrate de que `~/.local/bin` esté en tu `$PATH` (por defecto lo está en la mayoría de distribuciones Linux).

---

## 📖 Ejemplos de Uso

### 1. Decodificación simple
```bash
redecod "aGVsbG8gd29ybGQ="
redecod "68656c6c6f20776f726c64"
redecod "01101000 01100101 01101100 01101100 01101111"
```

### 2. Cadena anidada / multicapa (ej. Base64 + URL + Base64)
```bash
redecod "Wm14aFozdG9aV3hzYjE5M2IzSnNaSDAlM0Q="
```
*Salida:*
```text
Base64 → URL Encode → Base64
flag{hello_world}
```

### 3. Modo detallado (ver proceso en tiempo real)
```bash
redecod -v "texto_codificado"
```

### 4. Definir profundidad máxima
```bash
redecod --max-depth 10 "texto_codificado"
```

### 5. Salida limpia para scripts / pipes
```bash
echo "aGVsbG8=" | redecod -q
```

### 6. Guardar resultados en archivo
```bash
redecod -o resultados.txt "texto_codificado"
```

---

## 📜 Licencia

Distribuido bajo la Licencia MIT. Consulta `LICENSE` para más información.
