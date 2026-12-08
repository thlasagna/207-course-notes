# Chapter 8 Exercises: Answers

The class diagram for Question 1 is in
[library-uml-starter.puml](library-uml-starter.puml).

## Question 1: Noun–verb analysis

### Nouns

| Noun | Decision | Why |
|---|---|---|
| library | rejected | the whole system, not one class |
| member | **Member** | |
| item | **Item** (abstract) | |
| title | rejected → attribute of Item | a simple value |
| catalogue number | rejected → attribute of Item | a simple value |
| book | **Book** | |
| DVD | **DVD** | |
| three weeks / one week | rejected → `loanPeriodDays` field | values, not things |
| reference-only item | **ReferenceItem** | an item that cannot be borrowed |
| member number | rejected → attribute of Member | a simple value |
| hold | **Hold** | has to be remembered between actions |
| loan ("on loan") | **Loan** | needed to know who has an item and when it is due |
| librarian | **Librarian** | |
| catalogue | **Catalogue** | holds all the items |
| late fee | rejected → attribute of Member | a simple value |

### Verbs and responsibilities

| Verb phrase | Responsibility | Class |
|---|---|---|
| members borrow items | create a loan for an item | BorrowableItem (`borrow`) |
| cannot be borrowed | refuse borrowing | ReferenceItem (has no `borrow`) |
| log in with a member number | check the member number | Member (`logIn`) |
| place a hold on an item on loan | record a hold | Member starts it; BorrowableItem stores it |
| add new items to the catalogue | add an item | Librarian, using Catalogue (`addItem`) |
| waive a member's late fee | set the fee to 0 | Librarian, using Member (`setLateFee`) |

### Inheritance and interfaces

- **Book vs. DVD:** they differ only in their loan period, so the period is a
  field (`loanPeriodDays`) on `BorrowableItem`. `Book` and `DVD` remain small
  subclasses that set that field (21 and 7 days), because they are different kinds
  of media and may gain their own fields later, such as author or running time.
  Making them one class with a field would also be defensible.
- **Reference-only items:** only borrowable items realize the `Borrowable`
  interface, so `borrow` and `placeHold` simply do not exist on a
  `ReferenceItem`. The compiler then prevents borrowing one, instead of a runtime
  check.
- **Member and Librarian:** both are people the library knows about, so they
  share an abstract `LibraryUser` with a name. The specification says nothing
  else they share (it does not even say librarians log in), so the supertype is
  kept small.

## Question 2: Scenario walk-through

**Scenario:** a member places a hold on an item that is currently on loan.

| Step | Responsible class | Collaborates with |
|---|---|---|
| 1. The member logs in with their member number. | Member | — |
| 2. The member looks up the item by catalogue number. | Catalogue | Item |
| 3. Check that the item can be borrowed at all. | Catalogue / caller | Borrowable (a ReferenceItem does not realize it) |
| 4. Check that the item is currently on loan. | BorrowableItem (`isOnLoan`) | Loan |
| 5. Create the hold. | BorrowableItem (`placeHold`) | Hold, Member |
| 6. Remember the hold. | BorrowableItem (its `holds` list) | Hold |

Changes the walk-through forced on the first draft:

- **Step 4** had no class that could answer it, so `Loan` and the `currentLoan`
  link from `BorrowableItem` were added.
- **Step 6** needed somewhere to keep the hold, so `BorrowableItem` got a list of
  `Hold`s. The item is still there and easy to find when it is returned, which is
  when someone needs to know about its holds.

**Which class should know whether an item is on loan?**

1. **The item itself** (`BorrowableItem` keeps its `currentLoan`). This is easy:
   `item.isOnLoan()` needs no other object. The cost is that answering "what does
   this member have out?" means searching every item.
2. **A separate loan record** (for example a `LoanRegistry` holding every
   `Loan`). This makes per-member questions and overdue reports easy and keeps
   items simple. The cost is that every "is it on loan?" check has to go through
   the registry, and the registry and items can get out of step.

This design uses option 1, because the specification only ever asks about one
item at a time.

## Question 3: Use case

**Name:** Reserve a study room
**Primary actor:** Student

**Preconditions:**
- The student is signed in.
- The student has selected a room, a date and a time.

**Trigger:** The student asks to reserve the selected room.

**Success outcome:** The room is reserved for the student at that time, no other
reservation overlaps it, and the student sees a confirmation.

**Main success scenario:**
1. The student submits the reservation request for the selected room, date and
   time.
2. The system checks that the room is still free at that time.
3. The system records the reservation for the student.
4. The system shows a confirmation with the room, date and time.

**Extensions:**
- **2a. The room is no longer free** (someone else reserved it after the student
  selected it):
  1. The system tells the student the room is no longer available at that time.
  2. No reservation is recorded; the system state does not change.
  3. The student may pick another room or time (the use case starts again).
- **3a. The reservation cannot be saved** (for example, the system cannot reach
  its storage):
  1. The system tells the student the reservation failed and to try again.
  2. No reservation is recorded; the system state does not change.

**Review:** the use case pursues one goal (reserving one room). The preconditions
are facts, not steps. Each main step is a student action or something the system
visibly does. The failure paths are separate from the success path. The success
outcome can be tested. No screens, classes or database details are named.
