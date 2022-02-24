# R basics

## Objective
To study and review the section of R basics in general course prep material.

<div class="time-estimate">
Time estimated: 2h; taken: 2h; date started: 2022-01-16; date completed: 2022-01-16
</div>

## Progress

#### Source: [R basics](https://bcb420-2022.github.io/R_basics/)

1. Installing R and RStudio:

   * Already installed on the local machine. 

   * R version: 4.1.1

   * RStuodio version: 2021.9.0.351

   * Docker: More details on [Docker setup page](https://github.com/bcb420-2022/Yuewei_Wang/wiki/Docker-Set-up)

2. Setup R to work with it:

   * working directory `getwd()`: `[1] "/Users/floraw/Documents/BCB420"`

3. Console, Scripts and Notebooks:

   * RNotebooks: mixture of R markdown and code, could generate multiple format (i.e. .html), allows accurate record for procedures and multiple elements including text, figures, etc.

4. Getting help for R:

   * Use. `help()` or `?` to search for the help page or protocol of functions.

   * Available forums: [R-help mailing list](https://stat.ethz.ch/mailman/listinfo/r-help), [StackOverflow](https://stackoverflow.com/), [Rseek](https://blogs.uoregon.edu/rclub/2014/05/01/rseek-search-engine/), etc.

5. Basics of R syntax:

 * Operators: 

   * `+-*/` as the regular operators in coding style. Note `/` has remainder.
   * `^` as exponentiation
   * `%%` as the remainder a division
   * `%/%` as an integer division
   * `TRUE`, `FALSE`, `!` as the regular boolean in coding style.
   * `==`, `<=`,`>=`, `!=` as regular comparison in coding style.
   * `&` as and, `|` as or

 * Variables:

   * `<-` to assign variables

6. R scalars and vectors:

   * Scalar: single value item, i.e. `x <- 5`. Can use `objectInfo()` to check details.

   * Vector: ordered list of various items in the same type, i.e. `x <- c(0,1,2,3)`

   * Indexing: use `-` to omit items by index, i.e. `x <- x[-1]` removes the index 1 item. 

   * Vectorized operations: `x + 1` makes every element in x plus 1. 

   * Matrices: `dim(x) <- c(2, 3)`: make a 2-dimentional vectors with 2 rows and 6 columns. `rbind()` and `cbind()` are used for adding rows and columns. 

7. Data frames:

   * `read.table()` to read file and load as data frame.

   * `rownames()` and `colnames()` are used to set row and column name.

   * `nrow()` and `ncol()` returns number of rows and columns. 

   * Use `[,]` to retrieve one column, row, or any specific coordinates.

8. Lists:

   * Assign list by `list()` with specific size, ori, marker args.

9. Subsetting and filtering R objects:

   * Use `[]` or `[[]]` to extracts elements.

   * `order()` allows sort objects by values.

   * `grep()` return a list of index that matches the input substring.

10. Control structures of R:

    * if and else: `if (condition) {body} else {another body}`

    * conditional expressions: `all`, `any`, `is.character`, `is.null`, etc.

    * `||` and `&&` apply to vector, logical equivalent to `|` and `&`.

    * for loop: `for (i in 0:10) {body}` 

    * while loop: `while (condition 1 && condition2) {body}`

11. R Functions:

    * `log() ` calculates log, default base is 2.

12. Introduction to R Plots:

    * Generic plots: `plot()`, `hist()`, `barplot()`, etc.

    * Color pattern: package `RColorBrewer` provides palettes for sequential and qualitative differences and options for colorblind-safe and photocopy-friendly palettes.

    * `ggplot2 `: generally used graph package.

13. R Coding Style:

    * Use `<package>::<func>(g)` instead of loading the library `library()`.

    * Use spaces to separate parenthesis.

    * Name readable and meaningful variable names.

    * `if (<condition> == TRUE){body}` is better than not explcit the condition is true.

    * `[END]` marks the end of the script.

## Notes and References
Steipe, B. (2020). BCB420 - Computational System Biology. Unit 2 - R Basics. Retrieved January 16, 2022, from https://bcb420-2022.github.io/General_course_prep/