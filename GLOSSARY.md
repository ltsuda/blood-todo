# Todo domain

Domain language for the Blood to-do app's core increment.

## Language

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

**TodoFilter**:
Optional narrowing criteria for a Todo list: a case-insensitive title substring and a UTC calendar day.
_Avoid_: Query, search params
