# EmployeeManager — Code Explanation

## `add_employee(self, emp: EmployeeCreate)`

```python
name, manager_id = emp.name, emp.manager_id
```
**Step 1** — Unpacks the employee's name and manager ID from the Pydantic `EmployeeCreate` object passed in.

---

```python
if emp.emp_id in self.employees:
    raise ValueError(f"Employee ID '{emp.emp_id}' already exists.")
```
**Step 2** — Checks if the `emp_id` already exists in the `self.employees` dictionary. If yes, raises an error to prevent duplicates.

---

```python
if manager_id and manager_id not in self.employees:
    raise ValueError(f"Manager ID '{manager_id}' does not exist.")
```
**Step 3** — If a `manager_id` was provided, validates that it actually exists as an employee. Prevents assigning a non-existent manager. The `if manager_id` part skips this check when `manager_id` is `None`.

---

```python
self.employees[emp.emp_id] = emp.model_dump()
```
**Step 4** — Stores the employee. `emp.model_dump()` converts the Pydantic model into a plain Python dictionary (e.g., `{"emp_id": "E002", "name": "Bob", ...}`), stored under their `emp_id` as the key.

---

```python
self.manager_map[emp.emp_id] = manager_id
```
**Step 5** — Records who manages this employee in a separate `manager_map` dictionary. This makes manager lookups fast without scanning all employees.

---

## `get_manager(self, emp_id: str)`

```python
if emp_id not in self.employees:
    raise ValueError(f"Employee ID '{emp_id}' not found.")
```
**Step 1** — Verifies the given `emp_id` exists. Raises an error if not found.

---

```python
mgr_id = self.manager_map.get(emp_id)
```
**Step 2** — Looks up the manager's ID from `manager_map` using the employee's ID. Returns `None` if no entry exists.

---

```python
if not mgr_id:
    return "No manager assigned."
```
**Step 3** — If `mgr_id` is `None` (top-level employee with no manager), returns a friendly message instead of crashing.

---

```python
mgr = self.employees[mgr_id]
return f"{mgr_id}: {mgr['name']}"
```
**Step 4** — Uses the manager's ID to fetch their full record from `self.employees`, then returns a formatted string combining the ID and name, e.g., `"E001: Alice"`.

---

## Data Flow Summary

```
add_employee("E002", name="Bob", manager_id="E001")
        │
        ▼
self.employees = {
    "E001": {"emp_id": "E001", "name": "Alice", ...},
    "E002": {"emp_id": "E002", "name": "Bob", ...}
}
self.manager_map = {
    "E001": None,
    "E002": "E001"   ← Bob's manager is Alice
}
        │
get_manager("E002")
        │
        ▼
"E001: Alice"
```
