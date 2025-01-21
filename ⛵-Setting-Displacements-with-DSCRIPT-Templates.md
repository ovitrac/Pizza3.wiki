### 🎯 <kbd>Example2 - Part 3</kbd> - Setting Displacements with DSCRIPT Templates as shown in [`[example2ter.py](https://github.com/ovitrac/Pizza3/blob/main/example2ter.py)`](https://github.com/ovitrac/Pizza3/blob/main/example2ter.py)   🚀

#### 🧩 **Introduction**

In this continuation of the Pizza3 tutorial series, we demonstrate how to programmatically generate and manage **LAMMPS fix commands** for various types of atomic displacements using **DSCRIPT templates**. This approach enables modular, reusable, and highly customizable simulation workflows.

---

### 🌟 **What You Will Learn**

1. **Template Definition**:
   - Define displacements using DSCRIPT templates, enabling dynamic parameter evaluation.
   - Leverage modularity to adapt templates for different simulation needs.

2. **Supported Displacement Types**:
   - **Gravity** 🌍: Add gravitational acceleration to a group of atoms.
   - **Oscillation** 🌊: Simulate periodic motion with sinusoidal velocity components.
   - **Translation** ➡️: Move atoms at a constant velocity over a specified distance.
   - **Rotation** 🔄: Apply rotational motion around a defined axis with angular velocity.

3. **Template Execution**:
   - Parse and execute templates with DSCRIPT for dynamic generation of LAMMPS fix commands.
   - Select specific templates and customize parameters programmatically.

4. **Template Reusability**:
   - Save, load, and modify templates using DSCRIPT syntax for maximum flexibility.

---

### 🛠️ **Key Features**

#### **Dynamic Template Syntax** 📜

- Templates leverage DSCRIPT's `!` evaluation flag for Pythonic expressions.
- Use indexed variables (`${var[i]}`) for compact and clear parameter definitions.
- Modular sections encapsulate displacement types, ensuring clarity and reusability.

#### **Displacement Management** ⚙️

- Assign displacements to specific atomic groups using dynamic parameters.
- Calculate velocities, angular frequencies, and other properties directly in DSCRIPT.

#### **Modular and Reusable Workflow** ♻️

- Save selected templates to DSCRIPT files for future use.
- Reload templates to modify parameters and regenerate LAMMPS fix commands.

---

### 🧩 **Workflow**

#### 1️⃣ **Define Templates**

Define templates for gravity, oscillation, translation, and rotation displacements in DSCRIPT. Each template encapsulates:

- Parameters: Physical quantities such as velocity, acceleration, and angular velocity.
- Fix Commands: Dynamically generated LAMMPS commands.

#### 2️⃣ **Parse and Select Templates**

- Parse all templates into a single DSCRIPT instance (`M`).
- Select specific templates (e.g., "rotation" and "translation") for execution.

#### 3️⃣ **Save and Reload Templates**

- Save selected templates to a DSCRIPT file (`example2ter_selection.d.txt`).
- Reload the file into a new instance for parameter modification and validation.

#### 4️⃣ **Modify and Execute**

- Update parameters (e.g., translation distance) dynamically.
- Regenerate LAMMPS fix commands with the modified parameters.

---

### 📜 **Code Walkthrough**

#### **Step 1: Template Parsing**

Templates for displacements are defined as a multi-line string in DSCRIPT syntax and parsed into a single instance.

```python
from pizza.dscript import dscript

# Parse templates into a DSCRIPT instance
M = dscript.parsesyntax(movetemplates, name="move template database", authentification=False)
```

#### **Step 2: Template Selection**

Select specific displacement templates (e.g., "rotation" and "translation").

```python
# Select templates by name
Mselection = M("rotation", "translation")
print(Mselection.do(verbose=True))
```

#### **Step 3: Save Templates**

Save the selected templates to a DSCRIPT file for future use.

```python
# Save selected templates to file
MselectionScriptFile = Mselection.save("tmp/example2ter_selection.d.txt", overwrite=True)
```

#### **Step 4: Reload and Modify Templates**

Reload the saved templates and update parameters dynamically.

```python
# Reload DSCRIPT file
Dter = dscript.load(MselectionScriptFile)

# Update translation distance
Dter.DEFINITIONS.t_distance = [1e-3, 0, 0]
print(Dter.do(verbose=True))
```

---

### 🌟 **Outputs**

#### 📂 **Generated Files**:

- **Selected Templates File**: `tmp/example2ter_selection.d.txt`
- **LAMMPS Fix Commands**: Dynamically generated and displayed during execution.

#### 🛠️ **Example Fix Commands**:

For "rotation" and "translation" templates, the generated commands might look like:

```text
fix rfix rotatableatoms smd/setvel v_r_vx v_r_vy v_r_vz
fix tfix translatableatoms smd/setvel ${t_vel1} ${t_vel2} ${t_vel3}
```

---

### 🚀 **Next Steps**

1. **Extend Templates**: Add new displacement types or customize existing ones.
2. **Explore Modular Integration**: Combine displacement templates with forcefield definitions (`example2bis.py`) and region configurations (`example2.py`).
3. **Debug and Visualize**: Use LAMMPS' output files to validate displacement behavior.

---

### 🎓 **Key Takeaways**

- DSCRIPT templates enable **modular and dynamic simulation workflows**.
- By combining templates with the Pizza3 toolkit, you can manage complex simulations programmatically.
- The ability to save, reload, and modify templates fosters **reusability and flexibility** in simulation setups.

---


### 🚀 **Conclusion**

This example demonstrates the integration of physical properties into a simulation workflow using **Pizza3**. The simulation gains significant flexibility and realism by introducing forcefields, customizing region parameters, displacements and dynamically updating the script. The modular approach ensures the workflow remains reusable, debuggable, and easy to extend.