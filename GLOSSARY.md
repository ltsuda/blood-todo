# Todo domain

Domain language for the Blood to-do app.

## Language

**btd**:
The local command-line interface built from `todo.main` that calls `todo.service` in-process over `TodoStore.Sqlite`.
_Avoid_: todo server, remote client

**Todo**:
A tracked task with an identity, title, optional description, status, categories, and creation time.
_Avoid_: Task, item, entry

**TodoId**:
The opaque identifier of a Todo, assigned when the Todo is added.
_Avoid_: ID, row id, primary key

**Status**:
Whether a Todo is Open or Completed.
_Avoid_: State, done flag

**Category**:
One of the fixed labels a Todo may carry: Work, Personal, Home, Health, Finance.
_Avoid_: Tag, label, project

**Title**:
The required, non-blank text naming a Todo.
_Avoid_: Name, summary

**Description**:
The optional text giving a Todo more detail; it may be cleared.
_Avoid_: Notes, body, details

**DescriptionEdit**:
How an edit changes a Todo's Description: Keep it, Clear it, or Set it to new text.
_Avoid_: Description patch, notes mode

**TodoSort**:
The ordering chosen for a Todo list: Latest (creation time and TodoId descending), Oldest (creation time and TodoId ascending), or Title (case-insensitive title ascending with newest-first tie-breaking).
_Avoid_: Sort mode, order by

**TodoFilter**:
Optional narrowing and ordering criteria for a Todo list: a case-insensitive title substring, a UTC calendar day, and a TodoSort.
_Avoid_: Query, search params

**TodoError**:
The domain failure variants callers handle instead of message text: EmptyTitle, DuplicateCategory, InvalidDate, NotFound, Storage.
_Avoid_: Exception, error string, panic

**Selection**:
The Todo highlighted in the TUI list and acted on by list commands.
_Avoid_: cursor, focus, current row

**Focus**:
The screen element receiving keyboard input.
_Avoid_: selection, cursor

**Text cursor**:
Where typed text is inserted in a form field.
_Avoid_: selection, focus

**Modal**:
A dialog that takes over the screen until it is answered or dismissed.
_Avoid_: popup, overlay

**Detail pane**:
The area showing one Todo's full fields.
_Avoid_: view

**Form**:
The screen where a Todo is created or edited field by field.
_Avoid_: dialog, prompt
