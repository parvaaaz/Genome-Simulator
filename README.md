# 🧬 Genome Simulator

A C++ simulation of cellular genetics, implementing DNA/RNA operations, mutations, animal similarity comparison, and reproduction mechanisms.

This project models biological concepts including **genome structures**, **nucleotide mutations**, **chromosome crossover**, and **species similarity** through a text-based interactive interface.

---

## ✨ Features

- 🧬 **Genome modeling** — DNA double helix with RNA complement
- 🔬 **Small & big mutations** — point mutations and sequence replacements
- 🔄 **Crossover operations** — sexual reproduction simulation
- 🐾 **Animal similarity** — compare genomes between species
- 🌱 **Non-sexual reproduction** — asexual cloning with random mutations
- 📊 **Interactive CLI** — menu-driven interface

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| Language | C++ (C++11+) |
| Build | g++ / any C++ compiler |
| Interface | CLI (text-based) |

---

## 📁 Project Structure

```
Genome-Simulator/
│
├── src/
│   ├── main.cpp            # Main program with CLI menu
│   ├── Cell.h              # Cell, Genome, DNA/RNA classes
│   └── Animal.h            # Animal class with similarity & reproduction
│
├── README.md               # English documentation
└── README_fa.md            # فارسی مستندات
```

---

## 🚀 Getting Started

### Prerequisites

- C++ compiler (g++, clang++, or MSVC)
- C++11 or higher

### Compilation

```bash
g++ -std=c++11 src/main.cpp -o genome_simulator
```

### Running

```bash
./genome_simulator
```

---

## 🔬 How It Works

### Genome Structure
Each genome consists of a DNA double helix (two complementary strands) and an RNA transcript. Nucleotides follow base-pairing rules:
- **A ↔ T** (Adenine ↔ Thymine)
- **C ↔ G** (Cytosine ↔ Guanine)

### Mutation Types
| Type | Description |
|------|-------------|
| Small Mutation | Replace individual nucleotides |
| Big Mutation | Replace a sequence of nucleotides |
| Crossover | Exchange segments between two genomes |

### Animal Similarity
Two animals are considered the same species if they share ≥70% genome similarity AND have the same chromosome count.

---

## 📚 Educational Purpose

This project was developed to practice:
- Object-Oriented Programming in C++
- Header file organization
- Biological concept modeling
- CLI application design

---

## 👤 Author

**Mohammad Hosain Nazari**
Computer Science Student
Iran University of Science and Technology

---

## 📄 License

This project is for educational purposes.
