# **Automated Reasoning and Formal Verification**  

Lab materials for the course **Automated Reasoning and Formal Verification**
at the University of Trento (a.a. 2025/2026).  

**Video recordings** will be available on the [course website](https://didatticaonline.unitn.it/dol/course/view.php?id=43607).  

---

## Contributing Homework Solutions  

Students are encouraged to contribute their homework solutions:  

1. **Fork** this repository.  
2. **Add** your solution in the folder:
  ```./<lab>/homeworks-students-solutions/<username>hw<number>.<ext>```
3. **Open a pull request (PR)** to submit your work. See [GitHub's guide on contributing to a project](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project).  

I will review submissions and merge accepted PRs.  

---

## Software Setup - Do it before the first lesson!!! 

### MathSAT 
Download it from the [MathSAT website](https://mathsat.fbk.eu/download.html).  

### OptiMathSAT 
Download it from the [OptiMathSAT website](https://optimathsat.disi.unitn.it/pages/download-js.html).  

### PySMT
Install dependencies and set up PySMT with MathSAT:  

```bash
# 1. Create the virtual environment in you directory
python -m venv .venv

# 2. Attivate it
.\.venv\Scripts\Activate.ps1

# 3. Install course dependences
pip install -r requirements.txt
pysmt-install --msat
pysmt-install --z3
```

### nuXmv
Download it from the [nuXmv website](https://nuxmv.fbk.eu/download.html).  
