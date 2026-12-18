<!-- webwriter:metadata:start -->
# Logic Circuit (`@webwriter/logic-circuit@2.3.0`)
[License: MIT](LICENSE) · Version 2.3.0 · `npm install @webwriter/logic-circuit`

Create and simulate circuits with logic gates (AND, OR, XOR, etc.).
<!-- webwriter:metadata:end -->

<!-- webwriter:manual:start -->
## Authoring

Use the widget to explore a finished circuit (a half adder, a latch) or as a construction task. For a task, put only the INPUT and OUTPUT gates (and any given part) in the data block with `"connections": []`, inputs on the left and outputs on the right with room between them, state the task in the text next to the widget, and restrict the gates with the limit attributes: each allowed type gets the number the task permits, every other type 0. Leave `splitterallowed` unset unless the task limits copies, since every signal used twice needs a splitter. Readers can always add, wire and delete gates, so an authored circuit is only their starting point. Two switches, one lamp, and at most two AND gates and one NOT gate:

```html
<webwriter-logic-circuit andgateallowed="2" notgateallowed="1" orgateallowed="0" nandgateallowed="0" norgateallowed="0" xorgateallowed="0" xnorgateallowed="0"><script type="application/json" slot="data">{"gates":["0|INPUT|1600px|1130px","1|INPUT|1600px|1210px","2|OUTPUT|2060px|1170px"],"connections":[]}</script></webwriter-logic-circuit>
```

## Layout

Signals flow left to right: input ports are on a gate's left, output ports on its right. The board opens at 100 % with (1500, 1000) in the view's top-left corner. At the default widget width (720 px) the view reaches `left` about 2120; it is 360 px tall with up to five entries in the sidebar (INPUT and OUTPUT always count; a gate type whose limit is 0 is hidden) and about 63 px taller for each further entry, about 650 px with all ten. The toolbar and the trash can cover its top 90 and bottom 80 px. So keep every gate within `left` 1580–2060 and `top` 1100–1220, plus 63 px for each sidebar entry beyond five (to about 1500 with all ten); readers see gates beyond only after panning or the fit button. Columns 80–110 px apart (a gate is about 51 px wide) and rows 60–90 px apart keep the wires readable; seven columns 80 px apart fit between 1580 and 2060. Wires are drawn at right angles; crossings do not affect the simulation.

INPUT gates are switches and OUTPUT gates lamps: both show only "Input" or "Output" and true or false, green when true, no names. Stack inputs in the order the text names them (A above B) and refer to them by position, which is also their column in the truth table.

## Behavior

- A gate limit N > 0 shows count/N in the sidebar and refuses further gates of that type once N are in the circuit; -1 shows no count. Each limit counts only its own type, so splitters do not count toward a gate limit. Gates already in the data block count and stay, even beyond N. INPUT and OUTPUT gates are always available.
- The board shows the truth tables of single gates only (the sidebar's i button, a gate's menu, "Show all truth tables"). The circuit's own truth table is the `truth` signal and the conversion to a table; the board does not show it. For readers to fill it in, put an empty table in the text, its columns in reading order.
- Feedback circuits (latches) work. One change runs at most 200 ticks, so an oscillating circuit stops.
<!-- webwriter:manual:end -->

<!-- webwriter:reference:start -->
## Usage
Each widget is a custom element with a script and a stylesheet. From a CDN:

```html
<link href="https://cdn.jsdelivr.net/npm/@webwriter/logic-circuit/dist/widgets/webwriter-logic-circuit.css" rel="stylesheet">
<script type="module" src="https://cdn.jsdelivr.net/npm/@webwriter/logic-circuit/dist/widgets/webwriter-logic-circuit.js"></script>
<webwriter-logic-circuit></webwriter-logic-circuit>
```

With a bundler, run `npm install @webwriter/logic-circuit` and import `@webwriter/logic-circuit/widgets/webwriter-logic-circuit.js`.

## `WebwriterLogicCircuit` (`<webwriter-logic-circuit>`)

Logic circuit board for digital logic. Readers drag gates (NOT, AND, OR, NAND, NOR, XOR, XNOR), splitters, inputs (switches) and outputs (lamps) from the sidebar onto the board, wire them, switch the inputs and watch the signals and the truth tables of single gates. Use it to explore a given circuit, such as a half adder or a latch, or as a construction task with gate limits; answers are not checked. The circuit is the data block; without one the board starts empty.

Converts to a `table` and to `text/csv` (the circuit's truth table, as the `truth` signal), to `image/svg+xml` (the drawing with IEC symbols) and to `.json` (the data block, which it also imports, replacing the circuit).

| Name (Attribute Name) | Type | Description | Default |
| :-- | :-- | :-- | :-- |
| `allowsimulation` | `number` | Whether readers see the Simulate checkbox: 1 shows it, so they can stop and restart the simulation; 0 hides it. The simulation runs in both cases. From 0 to 1. Steps of 1. | `1` |
| `simulationdelay` | `number` | Milliseconds between simulation ticks. A signal passes one gate per tick, so lower values settle faster. At least 0 ms. | `500` |
| `notgateallowed` | `number` | How many NOT gates the circuit may hold: -1 any number, 0 hides NOT in the sidebar, N > 0 at most N. At least -1. Steps of 1. | `-1` |
| `andgateallowed` | `number` | How many AND gates the circuit may hold: -1 any number, 0 hides AND in the sidebar, N > 0 at most N. At least -1. Steps of 1. | `-1` |
| `orgateallowed` | `number` | How many OR gates the circuit may hold: -1 any number, 0 hides OR in the sidebar, N > 0 at most N. At least -1. Steps of 1. | `-1` |
| `nandgateallowed` | `number` | How many NAND gates the circuit may hold: -1 any number, 0 hides NAND in the sidebar, N > 0 at most N. At least -1. Steps of 1. | `-1` |
| `norgateallowed` | `number` | How many NOR gates the circuit may hold: -1 any number, 0 hides NOR in the sidebar, N > 0 at most N. At least -1. Steps of 1. | `-1` |
| `xnorgateallowed` | `number` | How many XNOR gates the circuit may hold: -1 any number, 0 hides XNOR in the sidebar, N > 0 at most N. At least -1. Steps of 1. | `-1` |
| `xorgateallowed` | `number` | How many XOR gates the circuit may hold: -1 any number, 0 hides XOR in the sidebar, N > 0 at most N. At least -1. Steps of 1. | `-1` |
| `splitterallowed` | `number` | How many splitters the circuit may hold: -1 any number, 0 hides the splitter in the sidebar, N > 0 at most N. At least -1. Steps of 1. | `-1` |

**Data block:** The circuit: its gates with their positions, and the wires between their ports.

<details>
<summary>JSON Schema</summary>

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://cdn.jsdelivr.net/npm/@webwriter/logic-circuit@2/schemas/circuit.schema.json",
  "title": "Logic circuit",
  "description": "The circuit of a <webwriter-logic-circuit>: its gates and the wires between their ports, both as lists of strings. Both keys are optional; a missing one is an empty list. The widget ignores entries it cannot read (an unknown type, a wrong port name, a wire between two outputs or two inputs, or to a gate that is not there) but keeps them in the block; importing a .json file with such an entry fails. The switch state of the inputs is not stored: every input starts off. The widget exports and imports the same object as a .json file.",
  "type": "object",
  "properties": {
    "gates": {
      "description": "The gates on the board, in any order.",
      "type": "array",
      "items": {
        "description": "A gate as `id|TYPE|left|top`. `id`: a whole number, 0 or more; give each gate its own (new gates get the highest id plus 1). `TYPE`: NOT; AND, OR, NAND, NOR, XOR or XNOR, with two inputs; SPLITTER, which copies its input to two outputs; INPUT, a switch that readers click; OUTPUT, a lamp that shows the value it receives. `left`, `top`: the gate's top-left corner in board pixels, written with `px`. The board is 3000 × 2000 px and opens at 100 % with the point (1500, 1000) in the view's top-left corner; at the default widget width, gates within `left` 1580–2060 and `top` 1100–1220 show without panning. The view is about 63 px taller, and `top` may be 63 px larger, for each sidebar entry beyond five (INPUT and OUTPUT are always entries; a gate type whose limit is 0 is hidden), up to about 1500 with all ten. A gate takes about 60 × 60 px. Connections name the gate by its key: the lowercase type, `Gate` and the id, such as `andGate3`.",
        "type": "string",
        "pattern": "^\\d+\\|(NOT|AND|OR|NAND|NOR|XOR|XNOR|SPLITTER|INPUT|OUTPUT)\\|-?\\d+(\\.\\d+)?(px)?\\|-?\\d+(\\.\\d+)?(px)?$",
        "examples": [
          "0|INPUT|1600px|1150px",
          "3|AND|1720px|1200px"
        ]
      }
    },
    "connections": {
      "description": "The wires, in any order.",
      "type": "array",
      "items": {
        "description": "A wire as `outPort|inPort`, from an output port to an input port; the reverse order is read too. A port is the gate's key followed by the port name. INPUT: `Out`. OUTPUT: `In1`. NOT: `In1`, `Out`. AND, OR, NAND, NOR, XOR, XNOR: `In1` (upper), `In2` (lower), `Out`. SPLITTER: `In1`, `Out2` (upper), `Out3` (lower), both carrying the input. Give each port at most one wire, as the board does: to use a signal twice, wire it into a SPLITTER, and chain splitters for more copies. An unconnected second input reads 0; a gate with no connected input sends no signal.",
        "type": "string",
        "pattern": "^[a-z]+Gate\\d+(In[12]|Out[23]?)\\|[a-z]+Gate\\d+(In[12]|Out[23]?)$",
        "examples": [
          "inputGate0Out|andGate3In1",
          "splitterGate4Out2|xorGate0In2"
        ]
      }
    }
  },
  "examples": [
    {
      "gates": [
        "0|INPUT|1600px|1150px",
        "1|NOT|1710px|1150px",
        "2|OUTPUT|1820px|1150px"
      ],
      "connections": [
        "inputGate0Out|notGate1In1",
        "notGate1Out|outputGate2In1"
      ]
    }
  ]
}
```

</details>

**Signals:**
- `outputs` (series): The values at the OUTPUT gates in reading order (top to bottom, then left to right): 1 for on, 0 for off. They follow the readers' switching; every output reads 0 while the simulation is off.
- `truth` (table): The truth table of the whole circuit: columns In1.., Out1.. (the INPUT and OUTPUT gates in reading order) and one row of 0/1 values per input combination, counting up in binary with In1 as the highest bit. Empty without inputs or outputs or with more than 8 inputs. Each row is simulated from a blank circuit, so a latch's hold row shows no stored value.

**Properties:**
- `localize`: i18n handler for the widget.

**CSS parts:**
- `board`: The workspace the gates sit on
- `gate`: Styles individual gate components on the board
- `line`: Styles the connecting lines between gates

**CSS properties:**
- `--circuit-background`: Background color of the workspace
- `--ww-text-color`: Text color, from the document theme
- `--ww-font-family`: Font, from the document theme
- `--ww-theme-accent-1`: Highlight of the drop target and of the truth table row in use

**Methods:**
- `clearCircuit()`: Widget action: removes every gate and wire.
- `deleteSelection()`: Widget action and key: removes the selected gates and wires.

**Editing config:** `label: Logic Circuit`

## Examples
Markup from the package's snippets: the most complete example of each widget variant, and one from each snippet. `…` marks a data URL shortened to its media type. Copy the structure and attribute encoding, then replace the content.

<details>
<summary>Half Adder: <code>&lt;webwriter-logic-circuit&gt;</code></summary>

```html
<webwriter-logic-circuit id="ww-5c046e59-9ab6-4c1c-9298-180636095471"><script type="application/json" slot="data">{"gates":["0|XOR|1970px|1226px","1|AND|1969px|1309px","2|INPUT|1601px|1117px","3|INPUT|1610px|1206px","4|SPLITTER|1716px|1125px","5|SPLITTER|1720px|1207px","6|OUTPUT|2058px|1225px","7|OUTPUT|2063px|1309px"],"connections":["inputGate2Out|splitterGate4In1","inputGate3Out|splitterGate5In1","splitterGate4Out3|andGate1In1","splitterGate4Out2|xorGate0In1","splitterGate5Out2|xorGate0In2","splitterGate5Out3|andGate1In2","xorGate0Out|outputGate6In1","andGate1Out|outputGate7In1"]}</script></webwriter-logic-circuit>
```

</details>

<details>
<summary>RS Flip-Flop: <code>&lt;webwriter-logic-circuit&gt;</code></summary>

```html
<webwriter-logic-circuit id="ww-1abdc33a-e482-4055-a621-7635bd97f8a1"><script type="application/json" slot="data">{"gates":["0|INPUT|1599px|1164px","1|INPUT|1600px|1325px","2|NAND|1722px|1196px","3|NAND|1756px|1388px","4|SPLITTER|1826px|1198px","5|SPLITTER|1874px|1377px","6|OUTPUT|2013px|1162px","7|OUTPUT|2015px|1324px"],"connections":["inputGate0Out|nandGate2In1","inputGate1Out|nandGate3In2","nandGate2Out|splitterGate4In1","splitterGate4Out3|nandGate3In1","nandGate3Out|splitterGate5In1","splitterGate5Out2|nandGate2In2","splitterGate4Out2|outputGate6In1","splitterGate5Out3|outputGate7In1"]}</script></webwriter-logic-circuit>
```

</details>

## Snippets
Examples and templates that WebWriter inserts as they are: Half Adder (`@webwriter/logic-circuit/snippets/halfadder.html`), RS Flip-Flop (`@webwriter/logic-circuit/snippets/RS-FlipFlop.html`).

*Attributes configure a widget in HTML; properties, methods and events are its JavaScript API. Signals are values a widget publishes; a widget with an id publishes them as `#id[signal]`, which another widget's effect attribute reads. Editing config describes how [WebWriter](https://webwriter.app) treats the widget.*
<!-- webwriter:reference:end -->

---
*Generated with @webwriter/build@2.0.0*
