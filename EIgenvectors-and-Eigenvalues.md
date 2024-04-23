# 1. What do we speak about ?

An eigenvector and eigenvalue are concepts in linear algebra that are associated with square matrices. Let's break down each term:

Eigenvalue:
An eigenvalue λ of a square matrix A is a scalar (a single number) that represents a factor by which an eigenvector is scaled when the matrix AA operates on it. Specifically, if A is an n×n matrix and v is a non-zero vector in Rn (or Cn), then vv is an eigenvector of A corresponding to the eigenvalue λλ if Av=λvAv=λv. This can also be written as (A−λI)v=0, where II is the identity matrix of the same size as A.

The eigenvalues of a matrix A are often crucial in understanding the behavior of linear transformations represented by AA. They provide information about how these transformations stretch or compress vectors in specific directions.

Eigenvector:
An eigenvector v of a square matrix A corresponding to an eigenvalue λ is a non-zero vector that, when multiplied by A, results in a new vector that is parallel to v, scaled by λ. In other words, Av=λv.

Eigenvectors are significant because they represent special directions in space that are unaffected (except for scaling) by the linear transformation defined by the matrix A. They are foundational in many areas of mathematics, physics, engineering, and computer science for understanding the behavior of linear systems and transformations.

Key Points:

    Eigenvalues and eigenvectors are related to the diagonalization of matrices and are used in various applications such as solving differential equations, analyzing dynamical systems, and understanding the behavior of physical systems.
    Eigenvalues and eigenvectors often reveal important information about the structure, symmetry, and stability of linear transformations and systems.
    Computationally, eigenvalues and eigenvectors can be found using numerical methods, such as the eigendecomposition (or spectral decomposition) for symmetric matrices or algorithms like the QR iteration or power iteration for general matrices.

Understanding eigenvalues and eigenvectors is foundational in linear algebra and is essential for many advanced topics in mathematics and its applications.