# Composing Field Routes — Instructions for LLMs

These instructions explain how to compose a **data field identifier** (including its optional **field route** and **functions**) in CrossmarX scripts. Follow the steps in order: first select the field, then define the route, and only then decide whether a function is needed.

Source: [Data field identifiers — CrossmarX Studio](https://studio.crossmarx.nl/webpage/281/data-field-identifiers) (Appendix A reference included; Appendices B and C are not relevant).

Data field identifiers are most frequently used:

- as an argument for the methods **get** or **put** on a record;
- in queries to define a result field, filter field, sort field or group field.

The examples below use Velocity syntax, but the data field identifiers are identical in other scripting languages.

---

## Step 1 — Select the field

A field (and its class) can be identified in two ways:

1. **By name.** Use the exact name as defined in the blueprint, or replace any special character by an underscore.
   - **Important:** when the name of the field contains a dot (`.`), you **must** replace the dot by an underscore.
2. **By ID.** Use the technical class ID and field ID from the blueprint instead of the names. IDs can be used everywhere names are used, also inside routes.

Examples for a record of class **person**:

```
$person.get('first name')    # exact blueprint name
$person.get('first_name')    # special characters replaced by underscores
```

Most classes have extra standard fields, usable with these identifiers:

- **createDate** — creation date of the record
- **createUser** — name of the user that created the record
- **modificationDate** — date of last modification
- **modificationUser** — name of the user that made the last modification

---

## Step 2 — Define the route to the field

A route describes how to get from the class of the current record to the class that contains the field. Choose the notation below, in this order.

### 2.1 Simple notation (class + field)

Use this when the class of the record is **directly related** to the class of the field, or has **at most one intermediary class**, **and** there is only one route between the classes. No explicit route needs to be written.

Write the class of the related record, a dot, and the field:

```
class_name.field_name
```

You may also use IDs: `class_id.field_id`.

**Example — foreign record (many-to-one).** Class **order** has a relation to class **person**; **person** has a field **first name**:

```
$order.get('person.first name')
```

**Example — connected table (one-to-many).** Class **person** has a connected class **order**, and **order** has a field **date**:

```
$person.get('order.order date')
```

> **Important:** using a field in a connected class always results in a **list of values**, except when a function is used (see step 3).

### 2.2 Explicit field route

Use an explicit **field route** when the simple notation cannot be used, i.e. when:

- the class of the record and the class of the field are related using **more than one intermediary class**, or
- there is **more than one route** from the class of the record to the class of the field.

A field route consists of a description of the field in the remote class plus an explicit description of the route, placed in **curly brackets** after the field identifier:

```
field_identifier { segment | segment | ... }
```

Segments are separated by a pipe symbol (`|`). Each segment describes one class relation:

```
ConnectedClass [foreign_key_field] >-- ForeignClass     # many-to-one
ForeignClass --< ConnectedClass [foreign_key_field]     # one-to-many
```

Direction rules:

- **`>--`** defines a **many-to-one** relation from the left-hand class to the right-hand class. The left-hand class holds the foreign key; the right-hand class is the foreign (referenced) class.
- **`--<`** defines a **one-to-many** relation from the left-hand class to the right-hand class. The right-hand class holds the foreign key and is the connected class; the result is a list.
- The class that **holds the foreign key** must be extended with the exact foreign key field within **square brackets**.

**Example.** Instead of `$order.get('person.first name')`, the formal notation is:

```
$order.get('person.first name {order [Person] >-- person}')
```

Here **order** is the connected class holding foreign key field **Person**, and **person** is the foreign class.

**Example — chaining segments.** An **order line** is related to **order**, and **order** is related to **person**:

```
$order_line.get('person.first name {order_line[Order] >-- order | order[Person] >-- person}')
```

The same examples in simple notation, written out formally:

```
$person.get('order.order date {person --< order[Person]}')
$person.get('first(order.order date {person --< order[Person]})')
$person.get('sum(order line.quantity {person --< order[Person] | order --< order line[Order]})')
```

**Self-relations.** The direction also works within one class. Suppose **person** has a field **Manager** pointing to another person:

```
$person.get('first name {person >-- person}')   # first name of the person's manager
$person.get('first name {person --< person}')   # list of first names of all persons managed by the current person
```

### 2.3 Simplifications

The explicit route may be written in a shorter form:

- If there is only **one single relation** between two classes, the foreign key field in square brackets may be **omitted**.
- The direction indicators **`--<`** and **`>--`** may be written with **any number of dashes**, including zero.
- The class of the remote field may be **skipped**, because the field always belongs to the last class in the route.
- **Whitespaces are irrelevant.**

So all of these are equivalent:

```
$order.get('person.first name {order [Person] >-- person}')
$order.get('first name {order > person}')
```

---

## Step 3 (optional) — Add a function

Only after the route is defined, you may wrap the field identifier in a **function**, or apply a function to a single segment of the route.

### 3.1 Function around the whole field identifier

```
function(simple_data_field_identifier)
```

This is especially useful to turn the list returned by a connected class into a single value:

```
$person.get('first(order.order date)')
$person.get('first(order.order date {person --< order[Person]})')
```

Allowed functions:

| Function | Result |
|---|---|
| **average** | The average of a list of numbers |
| **average_rounded** | The rounded average; the result is always a whole number |
| **concat** | Concatenation |
| **concat_unique** | Concatenation of the unique values, ordered alphabetically |
| **count** | The number of records in the connected table not having an empty value on the given field |
| **count_distinct** | The number of records in the connected table with distinct values on the given field, ignoring empty values |
| **first** | The value in the first record of the connected table |
| **last** | The value in the last record of the connected table |
| **maximum** | The maximum value |
| **minimum** | The minimum value |
| **sum** | The sum of all values |

### 3.2 Function on a single route segment

A function can also be applied to **one segment** of an explicit route, by placing it around that segment:

```
$person.get('organization.name{first(person --< person) | person --< person-organization | person-organization >-- organization}')
```

This applies **first()** only to the first segment. Compare:

```
# first() on the whole route: name of the first organization, related to the first managed person
$person.get('first(organization.name{person --< person | person --< person-organization | person-organization >-- organization})')

# first() on the second segment: organizations of all managed persons, then first connected person-organization records
$person.get('organization.name{person --< person | first(person --< person-organization) | person-organization >-- organization}')
```

---

## Reference — compact grammar

Simplified from Appendix A of the source document:

```
data_field_identifier       := function "(" simple_data_field_identifier ")"
                             | simple_data_field_identifier

simple_data_field_identifier := field_identifier
                             | class_identifier "." field_identifier
                             | field_identifier "{" segment_list "}"
                             | class_identifier "." field_identifier "{" segment_list "}"

segment_list                := segment ("|" segment)...

segment                     := class_identifier ["[" foreign_key_field_identifier "]"]
                               (">--" | "--<")
                               class_identifier ["[" foreign_key_field_identifier "]"]
                             | function_identifier "(" segment ")"

class_identifier            := class ID | class name converted to an identifier
field_identifier            := field ID | field name converted to an identifier
```

Notes:

- Square brackets (foreign key field) may be left out when only one relation exists between the classes.
- The class identifier in front of the field may be left out when it is clear from context; the field then belongs to the last class of the route.
- Dashes in the direction indicators may be repeated any number of times, including zero; whitespaces are irrelevant.
