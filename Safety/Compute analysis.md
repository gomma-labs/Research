# Compute analysis


Compute is a hard problem

We need compute, nvidia, sponsor us

```terminal
language: Ruby
script: class SudokuSolver
  DIGITS = (1..9).to_a.freeze

  def initialize(puzzle)
    @board = puzzle.map { |row| row.map(&:to_i) }
  end

  def candidates(board, row, col)
    box_row = row / 3 * 3
    box_col = col / 3 * 3

    box = board[box_row, 3].flat_map { |r| r[box_col, 3] }
    DIGITS - (board[row] + board.transpose[col] + box)
  end

  def solve(board = @board)
    loop do
      empty = []

      9.times do |r|
        9.times do |c|
          next unless board[r][c].zero?

          options = candidates(board, r, c)
          return nil if options.empty?

          empty << [r, c, options]
        end
      end

      return board if empty.empty?

      row, col, options = empty.min_by { |_, _, choices| choices.size }

      if options.size == 1
        board[row][col] = options.first
        next
      end

      options.each do |number|
        branch = board.map(&:dup)
        branch[row][col] = number
        result = solve(branch)
        return result if result
      end

      return nil
    end
  end
end

puzzle = %w[
  100007090
  030020008
  009600500
  005300900
  010080002
  600004000
  300000010
  040000007
  007000300
].map(&:chars)

start = Process.clock_gettime(Process::CLOCK_MONOTONIC)
solution = SudokuSolver.new(puzzle).solve

if solution
  solution.each { |row| puts row.each_slice(3).map { |s| s.join(" ") }.join(" | ") }
else
  puts "No solution found."
end

elapsed = Process.clock_gettime(Process::CLOCK_MONOTONIC) - start
puts "Execution time: #{format('%.4f', elapsed)} seconds"
```
