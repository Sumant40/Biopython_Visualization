# Visualization of COVID Protein Chains

This project demonstrates how to **retrieve, parse, and analyze protein structure data** from the **Protein Data Bank (PDB)** using Python and Biopython. The example specifically focuses on the COVID-19 protein structure with PDB ID `6YYT`.

---

## 📌 Project Overview

Proteins are essential biomolecules, and their structures can be studied using data available from the **RCSB Protein Data Bank (PDB)**. This project:

1. Extracts a PDB ID from a sequence identifier.  
2. Downloads the `.pdb` file for the given protein structure.  
3. Parses the file using **Biopython’s PDB module**.  
4. Lists the **protein chains** present in the structure.  

---

## ⚙️ Requirements

Install the following dependencies before running the notebook:

```bash
pip install biopython
```

Other standard libraries like `urllib` are included in Python by default.

---

## 🧬 Code Explanation

### 1. Define the Protein Sequence Identifier
```python
seq_id = "pdb|6YYT|A"
id = seq_id.split("|")[1]
print(id)   # Output: 6YYT
```
- `seq_id` represents a sequence identifier containing the PDB code and chain.  
- Using `.split("|")`, the PDB ID (`6YYT`) is extracted.  

---

### 2. Download the PDB File
```python
import urllib.request

url = "https://files.rcsb.org/download/6YYT.pdb"
urllib.request.urlretrieve(url, "6YYT.pdb")
print("Download complete!")
```
- Retrieves the **PDB file** from the **RCSB PDB database**.  
- Saves it locally as `6YYT.pdb`.  

---

### 3. Parse the Structure using Biopython
```python
from Bio.PDB import PDBParser

parser = PDBParser()
structure = parser.get_structure('6YYT', '6YYT.pdb')
structure
```
- `PDBParser()` reads `.pdb` files and creates a **Structure object**.  
- The structure contains multiple **models → chains → residues → atoms** in a hierarchical format.  
- Here, it loads `6YYT.pdb` as a structure named `"6YYT"`.  

---

### 4. Explore Protein Chains
```python
for chain in structure[0]:
    print(f'chain ID: {chain.id}')
```
- Accesses the **first model** (`structure[0]`).  
- Iterates through its **chains** and prints their IDs.  
- For PDB ID `6YYT`, the following chains are found:
  ```
  A, B, C, D, P, Q, T, U
  ```

These chains represent different **subunits of the protein complex**.

---

## 📊 Output Example

When the notebook is executed, the output includes:

```
Download complete!
chain ID: A
chain ID: B
chain ID: C
chain ID: D
chain ID: P
chain ID: Q
chain ID: T
chain ID: U
```

---

## 🔬 Working Principle

This project relies on the following principles:

- **Protein Data Bank (PDB):** Repository of experimentally-determined protein structures.  
- **Biopython’s PDB module:** Provides tools to **parse, manipulate, and analyze 3D protein structures**.  
- **Chain Identification:** Proteins often consist of multiple chains (subunits). Identifying them helps in structural biology, drug discovery, and computational modeling.  

---

## 🚀 Future Work

- Visualize the 3D structure using tools like **PyMOL**, **UCSF Chimera**, or **Biopython’s visualization extensions**.  
- Extract amino acid sequences from chains.  
- Perform structural alignments or docking studies.  

---

## 📂 File Structure

```
.
├── Visualtization.ipynb   # Jupyter notebook with code
├── 6YYT.pdb                # Downloaded PDB file (after execution)
└── README.md               # Project documentation
```

---

## ✍️ Author

- Developed as part of a **Biopython practice project** for learning **protein structure visualization and parsing**.
