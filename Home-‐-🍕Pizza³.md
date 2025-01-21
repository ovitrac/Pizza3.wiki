# 🍕 Pizza³: Python Ingredients for LAMMPS and Beyond

Welcome to the official **Pizza³** project wiki! Pizza³ is a Python toolkit designed to facilitate the creation, management, and analysis of LAMMPS simulations. With Pizza³, users can efficiently script, process, and visualize molecular dynamics simulations while benefiting from a modular and extensible framework. 🎉

## 🌟 Features

- 🧩 **Modular Design**: Easily extendable with reusable Python modules.
- ⚡ **Efficient Scripting**: Generate LAMMPS input scripts with Pythonic elegance.
- 🖥️ **Visualization Tools**: Process and visualize simulation results intuitively.
- 🧠 **Interoperability**: Seamless integration with LAMMPS and other molecular dynamics tools.

## 📄 Recent Publication

Our first publication on Pizza³ is now live! Check it out here: [[Article in Food Research International](https://www.sciencedirect.com/science/article/pii/S0963996924009785)](https://www.sciencedirect.com/science/article/pii/S0963996924009785). 

### 📜 Abstract Highlights

Pizza³ introduces a comprehensive framework for modeling and simulating food materials in molecular dynamics simulations. Key contributions include:

- A new methodology for parameterizing models specific to food safety applications.
- Innovative workflows for analyzing porous and reactive materials.
- Demonstration of Pizza³'s capabilities with practical case studies in food transformation and safety.

This paper serves as the scientific foundation for the Pizza³ project, bridging Python-based scripting with real-world challenges in food and materials science.

## 🚀 Getting Started

### Installation

To install Pizza³, clone the repository and follow the instructions below:

```bash
# Clone the repository
git clone https://github.com/ovitrac/Pizza3.git

# Navigate to the project folder
cd Pizza3

# Install dependencies
pip install -r requirements.txt
```

### Quick Start

Here's a quick start example demonstrating the syntax and functionality of Pizza³:

#### Example 1: Dynamic Script Creation

```python
from pizza.dscript import dscript

# Initialize a dscript object
S = dscript()

# Add script lines/items with placeholders for variables
S[3] = "instruction .... with substitution rules ${v1}+${var2}"
S['alpha'] = "another script template ${v3}"

# Set a custom attribute for a specific line
S[3].attribute1 = True

# Reorder script lines/items
T = S[[1, 0]]

# Define global variables in DEFINITIONS
S.DEFINITIONS.a = 1
S.DEFINITIONS.b = 2

# Update a script line and enable evaluation of its content
S[0] = "$a+$b"
S[0].eval = True

# Set a line as mandatory (not facultative)
S[3].facultative = False

# Access and print the content of specific script lines/items
print(S[3])       # Outputs: instruction .... with substitution rules ${v1}+${var2}
print(S['alpha']) # Outputs: another script template ${v3}

# Iterate through all script lines, printing their keys and content
for key, content in S.items():
    print(f"Key: {key}, Content: {content}")

# Retrieve and evaluate the content of a script line by its index
S.get_content_by_index(0, False)  # Retrieve without evaluation
S.get_content_by_index(0)         # Retrieve with evaluation

# Apply conditions to the execution of a script line
S[0].condition = "$a>1"
S[0].condeval = True
S.get_content_by_index(2)  # Condition not met, may result in an empty string

# Update the condition and evaluate again
S[0].condition = "$a>0"
S[0].do()  # Executes and evaluates the line content

# Create multiple variables in DEFINITIONS if they don't already exist
S.createEmptyVariables(["a", "b", "c", "d", "e"])

# Access and print all current definitions
print(S.DEFINITIONS)
```

#### Example 2: LAMMPS Header Initialization

```python
from pizza.dscript import dscript

# Initialize a dscript object with a custom name
R = dscript(name="ProductionExample")

# Define global variables (DEFINITIONS) for the script
R.DEFINITIONS.dimension = 3
R.DEFINITIONS.units = "$si"
R.DEFINITIONS.boundary = ["sm", "sm", "sm"]
R.DEFINITIONS.atom_style = "$smd"
R.DEFINITIONS.atom_modify = ["map", "array"]
R.DEFINITIONS.comm_modify = ["vel", "yes"]
R.DEFINITIONS.neigh_modify = ["every", 10, "delay", 0, "check", "yes"]
R.DEFINITIONS.newton = "$off"

# Define the script template, associating each line with a key
R[0]        = "% ${comment}"
R["dim"]    = "dimension    ${dimension}"
R["unit"]   = "units        ${units}"
R["bound"]  = "boundary     ${boundary}"
R["astyle"] = "atom_style   ${atom_style}"
R["amod"]   = "atom_modify  ${atom_modify}"
R["cmod"]   = "comm_modify  ${comm_modify}"
R["nmod"]   = "neigh_modify ${neigh_modify}"
R["newton"] = "newton       ${newton}"

# Generate a script instance and execute it
sR = R.script(units="$lj", comment="$my first dynamic script")
ssR = sR.do()

# Print the generated script
print(ssR)

# Save and reload the script
R.save(overwrite=True)
T = dscript.load(R.name)
print(repr(T))

# Modify and re-execute the script
ssT = R.script(units="$lj", comment="$my second dynamic script").do()
print(ssT)
```

## 📚 Documentation

Comprehensive documentation is available in the [[repository](https://github.com/ovitrac/Pizza3/tree/main)](https://github.com/ovitrac/Pizza3/tree/main). Dive into our tutorials, examples, and detailed API references to master Pizza³.

## 🤝 Contributing

We welcome contributions! Here’s how you can get involved:

1. Fork the repository.
2. Create a new branch for your feature or bugfix.
3. Submit a pull request with detailed notes on your changes.

Check out the [[CONTRIBUTING.md](https://github.com/ovitrac/Pizza3/blob/main/CONTRIBUTING.md)](https://github.com/ovitrac/Pizza3/blob/main/CONTRIBUTING.md) file for more details.

## 💡 Inspiration and Vision

Pizza³ aims to be the go-to toolkit for molecular dynamics enthusiasts in academia and industry. By bridging Python and LAMMPS, it provides:

- Simplified workflows
- Enhanced reproducibility
- Tools tailored for niche applications like food science and porous media

## ✨ Credits

Pizza³ is developed and maintained by [[Olivier Vitrac](https://github.com/ovitrac)](https://github.com/ovitrac) and contributors. Special thanks to the academic and industrial communities for their support and inspiration.

## 📫 Contact

For questions, suggestions, or support, feel free to open an issue or reach out at:

- GitHub Issues: [https://github.com/ovitrac/Pizza3/issues](https://github.com/ovitrac/Pizza3/issues)
- Email: [[olivier.vitrac@ægroparistech.fr](mailto:olivier.vitrac@agroparistech.fr)](mailto:olivier.vitrac@agroparistech.fr)

---

🎯 **Your contributions and feedback are what make Pizza³ thrive. Together, let’s cook up some molecular dynamics magic!** 🍕