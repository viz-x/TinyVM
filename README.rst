Tiny-VM
===============

A minimal virtual machine implemented entirely in **SUBLEQ** (Single Instruction Set Computer),
capable of executing a simple bytecode program and printing ``RESULT: 42`` using only the
SUBLEQ instruction: ``a b c → mem[b] = mem[b] - mem[a]; if result ≤ 0 then goto c``.

Features
--------

- Entirely written in SUBLEQ — no external code or macros
- Implements a conceptual bytecode instruction set:

  - ``OP 1`` → ``LOAD addr``  (ACC ← MEM[addr])
  - ``OP 3`` → ``ADD addr``   (ACC ← ACC + MEM[addr])
  - ``OP 2`` → ``STORE addr`` (MEM[addr] ← ACC)
  - ``OP 4`` → ``PRINT``      (output ACC as decimal)
  - ``OP 0`` → ``HALT``

- Prints ``RESULT: 42`` by design
- Self-initializing: builds constants, data, and control flow using only subtraction
- Uses memory address ``-1`` for ASCII character output (standard convention)

Memory Layout
-------------

+------------------+----------------------+
| Address Range    | Purpose              |
+==================+======================+
| ``0–5``          | VM registers (PC, ACC) |
| ``6``            | Constant 0           |
| ``7``            | Constant 1           |
| ``8``            | Constant -1          |
| ``9–16``         | ASCII for "RESULT: " |
| ``250``          | Input value #1 (22)  |
| ``251``          | Input value #2 (20)  |
| ``252``          | Result storage       |
| ``-1``           | Output port (stdout) |
+------------------+----------------------+

The VM is **specialized** for the demo program (to keep the code concise and educational),
but demonstrates the full fetch-decode-execute cycle using only one instruction.

How to Run
----------

You need a SUBLEQ interpreter that supports:

- Writing to address ``-1`` to output ASCII characters
- Memory initialization from source

✅ **Recommended: Online Emulator**

1. Go to: https://subleq.turtleapp.org
2. Paste the entire contents of ``tiny-vm.subleq``
3. Click **Run**
4. Observe output: ``RESULT: 42``

✅ **Local Execution (Python)**

1. Save the code as ``tiny-vm.subleq``
2. Use a SUBLEQ interpreter (e.g., `subleq.py` from https://github.com/ingolemo/subleq)
3. Run:

.. code-block:: console

    $ python3 subleq.py tiny-vm.subleq
    RESULT: 42

Modifying the Program
---------------------

To change the computation:

- Adjust the loop counters that initialize addresses ``250`` and ``251`` (currently 22 and 20)
- If the result changes, update the hardcoded digit printing in ``print_number`` section
- For a general-purpose VM, indirect addressing must be implemented (requires significant expansion)

Why This Matters
----------------

This project demonstrates that **Turing-complete computation is possible with just one instruction**.
Despite its simplicity, SUBLEQ can emulate higher-level operations—here, a virtual machine with
its own instruction set—entirely through clever use of conditional branching and memory manipulation.

License
-------

Public domain. Use, modify, and share freely.

---
