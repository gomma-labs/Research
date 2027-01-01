# Compute analysis


Compute is a hard problem

We need compute, nvidia, sponsor us

```terminal
language: R
script: # R — Sudoku Solver with Constraint Propagation and Backtracking

digits <- 1:9

candidates <- function(board, row, col) {
  box_row <- ((row - 1) %/% 3) * 3 + 1
  box_col <- ((col - 1) %/% 3) * 3 + 1

  box <- as.vector(board[
    box_row:(box_row + 2),
    box_col:(box_col + 2)
  ])

  setdiff(digits, c(board[row, ], board[, col], box))
}

solve_sudoku <- function(board) {
  repeat {
    empty <- which(board == 0, arr.ind = TRUE)

    if (nrow(empty) == 0) return(board)

    options <- lapply(seq_len(nrow(empty)), function(i) {
      candidates(board, empty[i, 1], empty[i, 2])
    })

    sizes <- lengths(options)

    if (any(sizes == 0)) return(NULL)

    best <- which.min(sizes)
    row <- empty[best, 1]
    col <- empty[best, 2]

    if (sizes[best] == 1) {
      board[row, col] <- options[[best]][1]
      next
    }

    for (number in options[[best]]) {
      branch <- board
      branch[row, col] <- number

      result <- solve_sudoku(branch)
      if (!is.null(result)) return(result)
    }

    return(NULL)
  }
}

puzzle <- matrix(c(
  1,0,0,0,0,7,0,9,0,
  0,3,0,0,2,0,0,0,8,
  0,0,9,6,0,0,5,0,0,
  0,0,5,3,0,0,9,0,0,
  0,1,0,0,8,0,0,0,2,
  6,0,0,0,0,4,0,0,0,
  3,0,0,0,0,0,0,1,0,
  0,4,0,0,0,0,0,0,7,
  0,0,7,0,0,0,3,0,0
), nrow = 9, byrow = TRUE)

elapsed <- system.time({
  solution <- solve_sudoku(puzzle)
})

if (is.null(solution)) {
  cat("No solution found.\n")
} else {
  for (row in seq_len(9)) {
    if (row %in% c(4, 7)) {
      cat("------+-------+------\n")
    }

    cat(
      paste(solution[row, 1:3], collapse = " "), "|",
      paste(solution[row, 4:6], collapse = " "), "|",
      paste(solution[row, 7:9], collapse = " "), "\n"
    )
  }
}

cat(sprintf("Execution time: %.4f seconds\n", elapsed["elapsed"]))
```
