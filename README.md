# Unsupported File Formats for `FileInputStream`

While `FileInputStream` in Java can technically read any file as a stream of bytes, it is **not recommended** for certain file formats, especially those requiring proper character encoding or structured parsing. Below is a list of common file formats that are **not well-suited** for direct use with `FileInputStream`:

---

## 1. **Text-Based Files (Require Encoding)**
- `.txt`
- `.csv`
- `.json`
- `.xml`
- `.yaml`, `.yml`
- `.md` (Markdown)
- `.html`, `.htm`
- `.properties`

> **Note:** For these files, use `FileReader` or wrap `FileInputStream` with an `InputStreamReader` to handle character encoding correctly.

---

## 2. **Source Code Files**
- `.java`
- `.py` (Python)
- `.js` (JavaScript)
- `.cpp`, `.c`
- `.go`
- `.rb` (Ruby)
- `.php`
- `.ts` (TypeScript)
- `.cs` (C#)

> **Note:** These are best processed as text files using character streams.

---

## 3. **Rich Text and Office Formats (Text-Heavy)**
- `.rtf`
- `.odt`
- `.tex`

---

## 4. **Other Formats Requiring Specialized Parsers**
- `.sql`
- `.log`
- `.ini`

---

## 5. **Web and Markup Files**
- `.svg`
- `.xhtml`
- `.jsp`

---

> `FileInputStream` will not interpret the structure or encoding of these files, which may lead to incorrect results, data corruption, or unreadable content. Always prefer character streams or specialized libraries for handling structured text or markup files.

---

## Summary Table

| File Type         | Example Extensions                        | Recommended Approach                  |
|-------------------|------------------------------------------|---------------------------------------|
| Plain Text        | `.txt`, `.csv`, `.json`, `.xml`          | `FileReader`, `InputStreamReader`     |
| Source Code       | `.java`, `.py`, `.js`, `.cpp`            | `FileReader`, `InputStreamReader`     |
| Markup/Web        | `.html`, `.md`, `.yaml`, `.svg`          | `FileReader`, `InputStreamReader`     |
| Rich Text/Office  | `.rtf`, `.odt`, `.tex`                   | Specialized Libraries                 |
| Config/Log        | `.ini`, `.log`, `.sql`, `.properties`    | `FileReader`, `InputStreamReader`     |

---

If you need advice on the best way to read or process a specific file format, feel free to ask!
