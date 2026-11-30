# Matrix Rank and Reduction

## About the Project

This project explores **matrix reduction and rank calculation** using
Python and an interactive HTML webpage. It includes Python
implementations for matrix operations and a browser-based learning
interface that explains the concepts and visualizes the steps.

## Repository Contents

  -----------------------------------------------------------------------
  File                                Description
  ----------------------------------- -----------------------------------
  `normal.py`                         Python script that applies row and
                                      column operations as part of a
                                      normal-form reduction of a matrix.

  `row echelon.py`                    Python script that performs row
                                      operations to reduce a matrix and
                                      calculates its rank.

  `Contents.html`                     Interactive webpage containing
                                      learning content on matrices and
                                      matrix rank, including a
                                      step-by-step visualizer for row
                                      echelon form and normal form.
  -----------------------------------------------------------------------

## Features

-   Demonstrates matrix reduction using row operations.
-   Includes a Python script for rank calculation.
-   Includes a normal-form reduction script using row and column
    operations.
-   Provides an interactive browser-based matrix visualizer.
-   Lets users enter a matrix and choose between **Row Echelon Form**
    and **Normal Form**.
-   Shows the reduction steps, operation history, and final rank in the
    visualizer.
-   Includes a short explanation of matrix rank and a worked example.

## Technologies Used

-   **Python**
-   **NumPy** -- for matrix operations in the Python scripts.
-   **HTML**
-   **CSS**
-   **JavaScript** -- for the interactive webpage and visualizer.

## Requirements

To run the Python scripts, install Python and NumPy.

Install NumPy with:

``` bash
pip install numpy
```

A modern web browser is required to open the HTML page.

## How to Run

### Run the Python scripts

1.  Clone or download this repository.
2.  Open the project folder in a terminal or in an editor such as VS
    Code.
3.  Install NumPy using the command above.
4.  Run the required script:

``` bash
python "row echelon.py"
```

To run the normal-form script:

``` bash
python normal.py
```

### Open the interactive webpage

1.  Open the project folder.
2.  Double-click `Contents.html`, or open it in a web browser.
3.  Navigate to **Matrices: System of linear equations** and then **Rank
    of matrix**.
4.  Select a method, enter a matrix, and use the controls to view the
    reduction steps.

## Notes

-   The Python files contain example matrix data in the code. Edit the
    matrix definition to try a different input.
-   The interactive visualizer is part of `Contents.html` and runs in
    the browser.
-   The webpage includes navigation entries for other mathematics
    topics, but their content is marked as coming soon.

## Contributors

Add the names of the project team members here.

------------------------------------------------------------------------

If you find this project useful for learning matrix reduction and rank,
feel free to explore the files and try different matrices.
