Lab 5 — Iteration
=================

Термін спливає: четвер 3 грудня 2026 23:59 PM

* * *

**Lab 5 — Products, not factorizations: iterative solvers, randomized SVD and spectral clustering**  
_Module 6. Released Saturday 14 November_

**Due**

**Thursday 03 December, 23:59**

**Defences**

Week of 07-11 Dec, scheduled per team (20 min); oral, individual, both members present (online)

**Teams**

2 students

**Points**

up to 6 (2 + 2 + 1 + up to 1)

**Late days**

Up to 5 of your 10, declared at submission

**Submit**

Two ipynb notebooks + readme file in Moodle per team

  
**What this lab is for**

Module 6 began with two matrices that do not fit in memory: the Laplacian of a large network and the kernel matrix of a large data set. For both, multiplying by a vector is cheap and factorizing is out of the question. This lab works only with products, and measures what decides the number of products you need: the spectrum, not the size.

You will implement the Jacobi and Gauss–Seidel methods and prove a sharper convergence criterion than the one in the notes. Then conjugate gradients will solve the same system in two steps where Gauss–Seidel needed a thousand. You will see CG's cost on an image-sized grid grow like √κ, remove the ill-conditioning caused by bad units with one division per unknown, and watch a sparse direct solver drown in its own fill-in in three dimensions. You will fit a kernel model whose kernel matrix is never stored. In the second notebook you will build the randomized SVD, find the case where a huge spectral gap does not save it, and cluster data with eigenvectors that Lanczos computes from products with a sparse graph.

  
**Core A — Iterative solvers**  
_Notebook: `Lab5-CoreA-iterative-solvers.ipynb`_

You implement Jacobi and Gauss–Seidel with a stopping rule that does not lie, and compare three thresholds for Jacobi's convergence on a 100-dimensional matrix _αI + vvT_, two of which turn out to be the same. You write CG yourself and explain why it needs two steps. On the grid Laplacian, built from Kronecker products, you predict the condition number in closed form, check CG's step count against the √κ bound as the grid is refined, precondition a badly scaled version, and compare CG with a sparse direct solver in two and three dimensions. Finally, you solve kernel ridge regression with a `LinearOperator` that computes the kernel matrix block by block from the data, and relate the number of CG steps to the effective dimension and to the quality of the fit.

**You will need** splitting methods, the Householder–John theorem and Richardson's rate (Lecture 6.1); CG, its optimality and the √κ bound, preconditioning and kernel ridge without forming _K_ (Lecture 6.2); Kronecker products ([pre-class lesson 6](https://learn.ucu.edu.ua/mod/lesson/view.php?id=158265 "Pre-class lesson 6")); kernel ridge regression (Lecture 4.2).

  
**Core B — Randomized SVD and spectral clustering**  
_Notebook: `Lab5-CoreB-randomized-spectral.ipynb`_

You implement the randomized SVD with power iterations and measure its error against the Eckart–Young optimum on matrices with slow and fast singular-value decay, and on a low-rank matrix plus noise, where it fails without power iterations in spite of a 25-fold spectral gap. You time it against the full SVD and against `svds`, also on a sparse matrix too large to store densely, and find out when it is not worth it. Then you cluster the two-moons data and the handwritten digits with the eigenvectors of a normalised graph Laplacian, computed by `eigsh`; you vary the graph and watch what the spectrum and the cost do, and compare Lanczos with shift-invert.

**You will need** the randomized SVD, Lanczos and `eigsh`, and the Johnson–Lindenstrauss lemma (Lecture 6.2); Eckart–Young (Lecture 5.2); graph Laplacians and spectral clustering (Lecture 4.2).

  
**Extensions**  
_Attempt at most one seriously. A second adds nothing to your mark, and a shallow attempt at one costs you the point. Extension 1 is at the end of Core A, Extension 2 at the end of Core B. End your extension with a short paragraph headed _Finding_._

1.  **A Nyström preconditioner.** At a small regularisation parameter, CG on the kernel system needs about a thousand products. Build a preconditioner from a few hundred sampled columns of the kernel matrix, apply it with the Woodbury identity, and find how many columns are needed to bring CG down to a handful of steps, and why that number is the effective dimension.
2.  **Johnson–Lindenstrauss before k-means.** Project 2000 points from 10 000 dimensions to far fewer with a random matrix, measure how much the distances change and whether the clustering survives, and find out why the theorem asks for more dimensions than the data have.

**What to submit**

One submission per team here in Moodle or one git repository, containing:

*   **Both notebooks, with all cells executed and outputs saved.** The defence starts from your numbers. A blank notebook means the assistant must run it, and that means extra waste of time.
*   **`README.md`** — team members, who did what, the numpy, scipy, matplotlib and scikit-learn versions your notebooks print, which extension you attempted, and anything you know to be broken or unfinished.
*   Any extra scripts you used.

**Before you submit, run _Restart & Run All_.** A notebook whose cells were executed out of order can display results that no fresh run reproduces, and that is the most common cause of a defence going badly. State in your `README` that the notebooks run top to bottom from a clean kernel. Do not change the random seeds: the defence uses your numbers.

Do not submit PDFs; the assistant will want to make changes and rerun it.

Saying plainly that something does not work is worth marks. A team that writes _“our CG needs 20 more steps than our teammate's on the same system, and we do not know why”_ is doing better science than one that hides it.

  
**Marking**

Core A, at defence

2

Core B, at defence

2

Code — runs, reproducible, readable

1

Extension, at the defence

up to 1

  
The **code point** is for work an assistant can run and read: a clean run from a fresh kernel, functions that do what their docstrings say, no dead cells, and no hard-coded numbers that should have been computed. It is not a style prize, and it is not awarded for length.

The code point also requires the rules stated at the top of each notebook. In short: nothing anywhere calls `np.linalg.inv` or `np.linalg.pinv`. In Core A, your solvers use the matrix only through products (and a triangular solve for Gauss–Seidel); iteration matrices, dense copies of sparse matrices and the full kernel matrix appear only in cells marked _check_. In Core B, the randomized SVD is your own code, and scikit-learn's randomized solvers appear only where a cell says _check_ or _compare_; eigenvectors of graphs come from `eigsh` on sparse matrices.

More points are available across the five labs than are credited, so one weak lab need not cost you anything.

  
**The defence**

Oral and individual. **Both members must be able to explain any part of the submission, including sections** they did not write. The assistant will ask you to interpret a number, to say why a step was taken, and in at least one case to change something and predict the outcome before running it.

Divide the _work_ however suits you — that is what a team is for, and the `README` should say who did what. A natural split is one core each. Do not divide the _understanding_. Before you submit, walk each other through the core you did not write until both of you could defend it alone. Teams that skip this step are the ones that lose marks, and they lose them on the half of the lab they were confident about.

Work you cannot explain does not receive credit.

  
**Deadlines and late days**

You have **10 late days in total** across the five labs, of which you may spend **up to 5 on this one**. Declare them at submission. Beyond that the standard penalty applies: 25% up to a week late, 50% from one to two weeks, and normally nothing accepted after that. Lab 5 overlaps with the [Tutorial 6.2](https://learn.ucu.edu.ua/mod/assign/view.php?id=155902 "Tutorial 6.2") workshop (late November) and with the main project window; plan for both.

  
**AI assistants**

You may use them to help you learn. The defence is oral and individual, and you are expected to explain every line you submit. In practice: use them the way you would use a textbook or a classmate, and do not submit anything you could not reconstruct on a whiteboard.

**The data**

There are no data files to download. Everything is loaded or generated inside the notebooks:

*   **Synthetic matrices and data** (both cores): the matrix _αI + vvT_, grid Laplacians in two and three dimensions, a smooth regression function of two variables observed with noise, test matrices with prescribed singular values, a sparse random matrix, and 20 Gaussian clusters in 10 000 dimensions, all from fixed seeds.
*   **Two moons** (Core B): `sklearn.datasets.make_moons`, 1500 points.
*   **Handwritten digits** (Core B): `sklearn.datasets.load_digits`, 1797 images of 8 × 8 pixels, bundled with scikit-learn.

**Environment**

Any recent Python 3 with `numpy`, `scipy` (1.12 or later, for the `rtol` keyword of `cg`), `matplotlib` and `scikit-learn`; Google Colab works out of the box. Each solved notebook runs top to bottom in about two minutes or less on a laptop (about 60 s for Core A and 100 s for Core B on ours). Both notebooks print their versions; keep that output. Timings, the last digits of quantities near rounding level, and the iteration counts of CG and Lanczos differ slightly between machines. Say so rather than tuning until the numbers match someone else's.

  
**Materials**

*   [Core A notebook](https://drive.google.com/file/d/1l-EWEdCzzd2tYvh-lMGBNEf7uqm7PtSN/view?usp=drive_link) (`Lab5-CoreA-iterative-solvers.ipynb`)
*   [Core B notebook](https://drive.google.com/file/d/1c6euvaGd0ofG3tW3rCgXWnEMEt8KARqA/view?usp=drive_link) (`Lab5-CoreB-randomized-spectral.ipynb`)

  
**Questions**

Ask in the course Slack channel rather than by direct message: if one team is stuck on something, others are too. Useful questions and useful answers both earn QA participation credit.

* * *

**Умови завершення:**

*   Зробити: Здайте роботу
    

  Здати роботу