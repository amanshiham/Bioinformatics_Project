# 🔍 DNA Motif & Pattern Finder

### **The Problem**
In bioinformatics, one of the most common tasks is finding the exact location of a specific sequence (a "motif") within a much larger strand of DNA or protein. Manually scanning thousands of base pairs for a specific pattern like `AATCCG` is nearly impossible and highly prone to error.

### **The Solution**
I wrote this Python utility to perform high-speed pattern matching using **Regular Expressions (Regex)**. The script takes a target sequence and a search pattern as input, then identifies the exact starting index of the motif. This is particularly useful for identifying restriction sites, primers, or conserved genetic regions.

---

### **🚀 Key Features**
*   **Regex Integration:** Uses Python's `re` module, allowing for sophisticated pattern matching (including potential support for degenerate bases).
*   **Coordinate Mapping:** Returns the precise 0-based index of the motif, which is standard for most bioinformatics data formats.
*   **Error Handling:** If the pattern isn't found, the script returns `-1`, providing a clear indicator for downstream automated pipelines.
*   **Interactive Input:** Designed for quick testing by allowing users to input sequences directly into the terminal.

---

### **🛠️ Built With**
*   **Python 3.x:** Leveraging the built-in `re` (Regular Expression) library for optimized string searching.

---

### **🏃 How to Run**

1.  **Clone the Repo**
    ```bash
    git clone [https://github.com/amanshiham/Bioinformatics_Project.git](https://github.com/amanshiham/Bioinformatics_Project.git)
    cd Bioinformatics_Project
    ```

2.  **Execute the Script**
    ```bash
    python search_motif.py
    ```

3.  **Example Usage**
    *   **Sequence:** `ATGCGATCGATCGTAGC`
    *   **Pattern:** `GATC`
    *   **Result:** `[4]` (The starting position of the first match)

---

### **💡 Pro-Tip for Researchers**
This script is currently set to return the *first* instance of a match. For complex analysis where you need *all* occurrences (like finding multiple cut sites for a restriction enzyme), you can easily modify the `if motif` block to return the full list.

### **🌱 Future Roadmap**
*   [ ] Support for IUPAC ambiguity codes (e.g., `N` for any base, `R` for purines).
*   [ ] Ability to search across multiple FASTA files simultaneously.
*   [ ] Visualization of the motif highlighted within the full sequence.

---
*Developed as part of my portfolio for M.Sc. AI in Biomedicine applications.*
