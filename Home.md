# Verifying PETSc Vector Components Using CIVL

This project demonstrates a modular approach to verifying PETSc’s vector module using the CIVL model checker. The work highlights how symbolic execution and model checking can be used to ensure the correctness of high-performance computing (HPC) software components.

---

## Overview

PETSc (the Portable, Extensible Toolkit for Scientific Computation) is a widely used library in scientific computing. It provides a rich set of parallel solvers and data structures—including vectors—that are critical to many applications. Given the importance of PETSc, ensuring its correctness is essential, especially for mission-critical applications. This project uses CIVL to verify core functionalities of PETSc’s vector operations.

---

## Introduction

- **Challenges in Scientific Computing:**  
  Modern scientific applications require robust numerical libraries that support efficient parallel execution and complex arithmetic. PETSc addresses these needs, but its extensive use of MPI, complex arithmetic, macros, and function pointers makes it difficult to ensure correctness through testing alone.

- **Importance of PETSc:**  
  PETSc’s widespread adoption in fields ranging from aerodynamics to cancer research means that any bugs could have significant consequences. Despite a comprehensive test suite, subtle defects—especially in parallel code—might go unnoticed.

- **Verification Approach:**  
  We employ CIVL for symbolic execution and model checking. CIVL extends standard C with verification primitives (e.g., `$input`, `$assert`, `$assume`) to explore all possible execution paths over bounded inputs.

---

## Abstraction

### Abstract Vector Library

- **Purpose:**  
  An abstract vector type (`$vec`) was developed in CIVL-C to represent vectors functionally. This library provides operations such as creation, addition, scalar multiplication, and norm computation.

- **Key Functions:**  
  - `$vec_make_from_dense(int len, STYPE *vals)`
  - `$vec_len($vec vec)`
  - `$vec_add($vec vec1, $vec vec2)`
  - `$vec_scalar_mul(STYPE a, $vec vec)`
  - `$vec_norm($vec vec, int p)`

- **Complex Number Support:**  
  A header file defines the macro `STYPE` as either `$complex` or `$real`, allowing the library to be used generically. The header also includes implementations for complex operations (e.g., addition, multiplication).

### Representation Functions

- **Conversion Functions:**  
  The helper function `petscToCivlVec` converts PETSc vector data to the abstract `$vec` representation. Conversely, `civlToPetscVec` converts an abstract vector back to a PETSc vector. These functions simplify the formulation of assertions during verification.

---

## Modular Verification Approach

### Spec Stubs

- **Concept:**  
  For each PETSc function under verification, a simplified “spec stub” version is created. This stub provides a concise, high-level implementation based on the mathematical specification in the PETSc documentation.

- **Example:**  
  The spec stub for `VecAXPY` computes the operation \(y := \alpha x + y\) using the abstract vector library. It uses helper functions such as `petscToCivlVec` and `civlToPetscVecCopy` to perform conversions.

### Driver Programs

- **Purpose:**  
  Dedicated driver files are written for each function. The driver initializes symbolic inputs (e.g., vector sizes, elements, scalar values) using CIVL’s `$input` and `$assume` primitives and then calls both the PETSc and spec stub versions.

- **Preprocessor Directives:**  
  Using the command-line flag (e.g., `-DVecAXPY=VecAXPY_spec`) in combination with `#undef VecAXPY` in the driver file, the verification process replaces the original function calls with calls to the spec stub. This enables CIVL to verify the correctness of the specification without altering the driver code.

---

## Results and Outcomes

- **Verified Functions:**  
  A number of vector operation functions (including `VecAXPBY`, `VecDot`, `VecMAXPBY`, `VecMTDot`, `VecSetValuesBlocked`, `VecAXPBYPCZ`, `VecDotRealPart`, `VecMaxPointwiseDivide`, `VecNorm`, `VecScale`, `VecTDot`, `VecAXPY`, `VecCopy`, `VecGetValues`, `VecMAXPY`, `VecNormalize`, `VecSet`, `VecWAXPY`, `VecAYPX`, `VecMax`, `VecMin`, `VecNormAvailable`, and `VecSetValues`) have been verified.

- **Scale of Verification:**  
  Out of roughly 80 vector operation functions in the module, 26 have been verified. In particular, 23 functions were chosen sequentially from the source file `rvector.c`, and 3 functions were selected arbitrarily from `bvec2.c`.

- **Example – VecNorm:**  
  The `VecNorm` function was verified using a configuration that varied the number of MPI processes from 1 to 5 and the vector length from 1 to 5. This run explored approximately 1.3 million transitions and 770,000 states in about 4 minutes, using roughly 3.6GB of memory. No errors were detected.

- **Example – VecAXPY:**  
  The CIVL output for `VecAXPY` shows that, whether the scalar \(\alpha\) is zero or non-zero, the actual and expected outputs match exactly, confirming functional correctness.

---

## Conclusions and Future Work

This work demonstrates that a modular approach to formal verification using CIVL is feasible for a complex scientific library like PETSc. By verifying core vector operations and establishing a framework using spec stubs and executable drivers, we have laid the groundwork for further verification efforts. Future work will extend this methodology to PETSc’s matrix operations and more advanced parallel features, with the long-term goal of integrating CIVL-based verification into PETSc’s continuous integration process.

---

## References

- Balay et al., *Efficient Management of Parallelism in Object Oriented Numerical Software Libraries*, 1997.
- PETSc Users Manual.
- King, J.C., *Symbolic Execution and Program Testing*, CACM, 1976.
- Clarke et al., *Model Checking*, MIT Press, 2018.
- Siegel et al., *CIVL: The Concurrency Intermediate Verification Language*, 2015.
- Zheng et al., *Formal Verification of MPI Programs with CIVL*, 2015.
- Luo & Siegel, *Verifying HPC Programs with Symbolics + Concurrency*, 2018.