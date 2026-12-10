<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a 2-to-1 multiplexer built from logic gates and designed in Wokwi for the IHP SG13G2 process. It selects one of two input bits and passes it to the output:

Y = (A AND NOT S) OR (B AND S)

It uses one NOT gate, two AND gates and one OR gate. When S = 0 the output follows A, and when S = 1 the output follows B.

| S | A | B | Y |
|---|---|---|---|
| 0 | 0 | x | 0 |
| 0 | 1 | x | 1 |
| 1 | x | 0 | 0 |
| 1 | x | 1 | 1 |

Pin mapping:

- `ui[0]` = A (data input 0)
- `ui[1]` = B (data input 1)
- `ui[2]` = S (select)
- `uo[0]` = Y (multiplexer output)

## How to test

Set the input switches for A, B and S (`ui[0]`, `ui[1]`, `ui[2]`) and read the output on `uo[0]`. With S = 0, toggle A and check that Y follows A. With S = 1, toggle B and check that Y follows B. All 8 combinations of A, B and S can be tested this way. The design is purely combinational, so no clock or reset is needed.

## External hardware

None. An LED connected to `uo[0]` can be used to see the output.
