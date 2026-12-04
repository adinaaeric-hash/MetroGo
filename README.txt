METROGO SELF-SERVICE TICKET MACHINE  -  Lab 13 Open-Ended Lab
==============================================================

HOW TO OPEN IN ECLIPSE (fastest way)
  1. File > Import > General > Existing Projects into Workspace > Next
  2. "Select archive file" > Browse > choose MetroGo.zip > Finish
  3. If JUnit shows errors: right-click project > Build Path > Add Libraries > JUnit > JUnit 5
  4. Run: right-click src/metrogo/MetroGoApp.java > Run As > Java Application
  5. Tests: right-click test/metrogo/model/TicketMachineTest.java > Run As > JUnit Test

ADMIN PASSWORD:  admin123

PROJECT STRUCTURE
  src/metrogo/MetroGoApp.java              main() - starts the program
  src/metrogo/model/   (business logic, NO Swing code)
      Route.java                           route name + base fare
      TicketType.java                      enum Single / Return / Day Pass (1.0 / 1.8 / 2.5)
      PassengerCategory.java               enum Adult / Child / Senior (1.0 / 0.5 / 0.6)
      Ticket.java                          an issued ticket + receipt text
      TicketMachine.java                   selectRoute, calculateFare, insertMoney,
                                           buyTicket, refund, getChange, admin methods
      ChangeCalculator.java                greedy change breakdown (Smart change)
      TicketMachineException.java          base custom exception
      InsufficientFundsException.java      custom exception
      InvalidSelectionException.java       custom exception
      OutOfPaperException.java             custom exception
      ExactChangeUnavailableException.java custom exception
  src/metrogo/view/    (GUI only)
      MetroGoFrame.java                    main kiosk window (JFrame)
      AdminDialog.java                     password-protected staff dialog (JDialog)
      Theme.java                           shared colours, fonts, button style
  test/metrogo/model/TicketMachineTest.java   11 JUnit 5 tests

ENHANCEMENTS CHOSEN (Task 3 Part A)
  1. Admin mode  - password dialog, refill paper, total sales, tickets per route
  2. Smart change - change given as notes (e.g. "1 x Rs 50, 1 x Rs 10") using a
                    greedy algorithm; refuses the sale if exact change is impossible
  (Bonus: keyboard mnemonics Alt+B/I/C/R/A and tooltips on every control.)

LAYOUT MANAGERS USED
  BorderLayout (frame, sections), BoxLayout (left column, title), GridBagLayout
  (journey form), GridLayout (banknote keypad, summaries), FlowLayout (radio row,
  action buttons). No setLayout(null) anywhere.

GENERATE JAVADOC
  Project > Generate Javadoc... > tick MetroGo/src > Destination: <project>/doc > Finish
  ("no comment" warnings on private fields are normal and harmless.)
