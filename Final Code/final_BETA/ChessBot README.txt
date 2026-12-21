This is a great program but I want things easier to read with comments about what each function does. 

I want more simple functions like "switch_turn()" instead of coding in sg.board.turn = ... in multiple functions

It might be helpful to sit down and write pseudo code for exactly what needs to happen from start to finish (including waiting for user confirmation, when exactly to get screenshots/current tiles..., when to looks for dialog boxes) use Microsoft Notes so that you can edit easily.

Redefine functions to be more standardized and literal.

Use exceptions and error handling. Make sure we understand and are utilizing the entire fen and python chess propteries, attributes, functions. If stockfish or python chess fail, can that be recorded in a json and rebooted? Rebooting and loading would also be written in the pseudo code mentioned above.

The goal is to make it robust so that it can run on an old computer forever and send email updates on who it has played when it has lost and uses statistics to make errors and be slow and throw the game, etc.

*Define purposes of each library (Stock and Gary what exactly do they do, Python-Chess, Stockfish, even the ChessBot.py, ... what do each of them do, what do they need as input and what do they need as output) then write functions that manage the communication between the each of them. Is there a way to use Object Oriented Programming to simplify this? Maybe, maybe not