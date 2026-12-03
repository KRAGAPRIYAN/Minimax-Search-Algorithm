# EXPERIMENT 6: IMPLEMENT MINIMAX SEARCH ALGORITHM FOR A SIMPLE TIC-TAC-TOE GAME

**Name:** K RAGAPRIYAN
**Register Number:** 212225040323

## AIM

To implement the Minimax Search Algorithm for a simple Tic-Tac-Toe game using Python 3.

## THEORY AND PROCEDURE

To begin, let us define what it means to play a perfect game of Tic-Tac-Toe.

If I play perfectly, every time I play, I will either win the game or draw the game. Furthermore, if I play against another perfect player, I will always draw the game.

How can we describe these situations quantitatively? We can assign scores to the end-game conditions:

- If I win, I get **+10 points**.
- If I lose, I get **-10 points**.
- If the game ends in a draw, I get **0 points**.

Thus, we can determine a possible score for any end-game state.

## LOOKING AT A BRIEF EXAMPLE

To understand this concept, let us consider an example from near the end of a game, where it is my turn to play as X.

My goal is to maximize my final game score.

![Original Minimax Example 1](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/498656fc-79ce-4234-a623-06568bad8dda)

If the top of this image represents the current game state, there are three possible moves. One of these moves clearly results in a win for X, earning +10 points.

If I do not make that move, O could easily win. Therefore, my goal as the first player is to select the move that produces the maximum score.

## BUT WHAT ABOUT O?

We should assume that O is also playing to win the game. However, from X's perspective, O wants to choose the move that produces the lowest possible score for X.

In other words, O wants to minimize X's ultimate score.

Let us consider the two other game states in which X does not immediately win.

![Original Minimax Example 2](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/029b1a70-e92e-46c0-9a32-d6aea98ecd9d)

The choice is clear. O would select a move that results in a score of -10 for X.

## DESCRIBING MINIMAX

The key to the Minimax Algorithm is the back-and-forth decision-making process between two players.

- The maximizing player tries to select the move with the highest score.
- The minimizing player tries to select the move with the lowest score.

The scores of the available moves are determined by considering the opponent's possible responses. This process continues recursively until the game reaches an end state.

The Minimax Algorithm can be described as follows:

1. If the game is over, return the score from X's perspective.
2. Otherwise, generate all possible game states for every available move.
3. Create a list to store the scores.
4. For each possible state, calculate the Minimax result and add it to the score list.
5. If it is X's turn, return the maximum score from the list.
6. If it is O's turn, return the minimum score from the list.

This algorithm is recursive because it switches between the two players until a final score is obtained.

## MINIMAX ALGORITHM EXECUTION

The following image illustrates the execution of the Minimax Algorithm using a complete move tree.

![Original Minimax Move Tree](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/12b82542-54fb-47e7-8f76-b75fddc40f92)

1. It is X's turn in State 1. X generates States 2, 3 and 4 and calls Minimax on those states.
2. State 2 adds a score of +10 to State 1's score list because the game has reached an end state.
3. States 3 and 4 are not end states. Therefore, State 3 generates States 5 and 6, while State 4 generates States 7 and 8.
4. State 5 adds a score of -10 to State 3's score list. Similarly, State 7 adds a score of -10 to State 4's score list.
5. States 6 and 8 generate their available moves, which are end states. Both add a score of +10 to their respective score lists.
6. Since it is O's turn in States 3 and 4, O selects the minimum score. Therefore, both states return -10.
7. Finally, the score list for States 2, 3 and 4 contains +10, -10 and -10, respectively. Since X wants to maximize the score, it selects State 2, which results in an immediate win.

## PROGRAM

```python
# Minimax Search Algorithm for Tic-Tac-Toe

def print_board(board):
    for i in range(0, 9, 3):
        print(" | ".join(board[i:i+3]))
        if i < 6:
            print("---------")

def check_winner(board):
    win_positions = [
        (0, 1, 2), (3, 4, 5), (6, 7, 8),
        (0, 3, 6), (1, 4, 7), (2, 5, 8),
        (0, 4, 8), (2, 4, 6)
    ]

    for a, b, c in win_positions:
        if board[a] == board[b] == board[c] and board[a] != " ":
            return board[a]

    return None

def minimax(board, is_maximizing):
    winner = check_winner(board)

    if winner == "X":
        return 10
    elif winner == "O":
        return -10
    elif " " not in board:
        return 0

    if is_maximizing:
        best_score = -float("inf")

        for i in range(9):
            if board[i] == " ":
                board[i] = "X"
                score = minimax(board, False)
                board[i] = " "
                best_score = max(score, best_score)

        return best_score

    else:
        best_score = float("inf")

        for i in range(9):
            if board[i] == " ":
                board[i] = "O"
                score = minimax(board, True)
                board[i] = " "
                best_score = min(score, best_score)

        return best_score

def find_best_move(board):
    best_score = -float("inf")
    best_move = -1

    for i in range(9):
        if board[i] == " ":
            board[i] = "X"
            score = minimax(board, False)
            board[i] = " "

            if score > best_score:
                best_score = score
                best_move = i

    return best_move

# Main program
board = [" "] * 9

print("TIC-TAC-TOE GAME")
print("Positions are numbered from 1 to 9.")

print_board([str(i) for i in range(1, 10)])

while True:
    try:
        move = int(input("Enter your move (O) (1-9): ")) - 1

        if move < 0 or move > 8 or board[move] != " ":
            print("Invalid move! Try again.")
            continue

        board[move] = "O"

        print("\nCurrent Board:")
        print_board(board)

        if check_winner(board) == "O":
            print("You win!")
            break

        if " " not in board:
            print("Game Draw!")
            break

        computer_move = find_best_move(board)
        board[computer_move] = "X"

        print("\nComputer's Move (X):")
        print_board(board)

        if check_winner(board) == "X":
            print("Computer wins!")
            break

        if " " not in board:
            print("Game Draw!")
            break

    except ValueError:
        print("Please enter a valid number.")
```

## SAMPLE INPUT AND OUTPUT

### ORIGINAL SAMPLE OUTPUT

**Original Sample Images:**

![Original Sample Output 1](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/6b668685-8bcc-43c5-b5c2-ddd43f3da84a)

![Original Sample Output 2](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/8ca1b08a-8312-4ef5-89df-e69b7b2c3fa2)

![Original Sample Output 3](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/dc06427a-d4ce-43a1-95bd-9acfaefac323)

![Original Sample Output 4](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/a8a27e2a-6fd4-46a2-afb5-6d27b8556702)

![Original Sample Output 5](https://github.com/natsaravanan/19AI405FUNDAMENTALSOFARTIFICIALINTELLIGENCE/assets/87870499/a2acb6a1-ed8e-42e5-8968-fe805e4b0255)

---

## YOUR INPUT

The program accepts your moves as input during the game.

```text
Enter your move (O) (1-9): 1
Enter your move (O) (1-9): 5
Enter your move (O) (1-9): 9
```

## YOUR OUTPUT

The computer automatically selects its moves using the Minimax Algorithm.

```text
TIC-TAC-TOE GAME
Positions are numbered from 1 to 9.

1 | 2 | 3
---------
4 | 5 | 6
---------
7 | 8 | 9

Enter your move (O) (1-9): 1

Current Board:
O |   |  
---------
  |   |  
---------
  |   |  

Computer's Move (X):
O |   |  
---------
  | X |  
---------
  |   |  

Enter your move (O) (1-9): 5
Invalid move! Try again.
```

**Note:** The above is an illustrative interaction. The actual computer moves depend on the moves entered by the user. The computer plays as X, and the user plays as O.

---

## RESULT

Thus, the Minimax Search Algorithm for a simple Tic-Tac-Toe game was successfully implemented using Python 3. The computer selects its moves using the Minimax strategy to play optimally.