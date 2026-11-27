# Study planner extension — learning exercise

This is a standalone example for experimenting with Pi's tool calling. It does not change the agent core. The tool calculates an equal time allocation; the model is responsible for composing a schedule. The example has not yet been run against this checkout.

## Create the extension

Save the following as `study-planner.ts` in the repository root:

```typescript
import { Type } from "@earendil-works/pi-ai";
import { defineTool, type ExtensionAPI } from "@earendil-works/pi-coding-agent";

const studyPlanner = defineTool({
	name: "study_planner",
	label: "Study Planner",
	description: "Calculate available study time per topic.",
	parameters: Type.Object({
		days: Type.Integer({ minimum: 1, maximum: 365 }),
		hoursPerDay: Type.Number({ minimum: 0.5, maximum: 24 }),
		topics: Type.Integer({ minimum: 1, maximum: 1000 }),
	}),
	async execute(_toolCallId, params) {
		const totalHours = params.days * params.hoursPerDay;
		const hoursPerTopic = totalHours / params.topics;
		return {
			content: [
				{
					type: "text",
					text: `Total study time: ${totalHours} hours. Average per topic: ${hoursPerTopic.toFixed(2)} hours.`,
				},
			],
			details: { totalHours, hoursPerTopic },
		};
	},
});

export default function (pi: ExtensionAPI) {
	pi.registerTool(studyPlanner);
}
```

## Run from the repository root

Use Node.js 22.19.0 or newer. Install and build as described in the root README.

```powershell
npm install --ignore-scripts
npm run build
.\pi-test.bat -e .\study-planner.ts --no-builtin-tools
```

Authenticate using /login and choose a model using /model. Test in a trusted local environment. Disabling built-in tools is not a security sandbox.

## Manual test cases

Ask the model to call the study_planner tool with these inputs and inspect the tool output.

| Days | Hours/day | Topics | Total hours | Average hours/topic |
| --- | --- | --- | --- | --- |
| 14 | 3 | 10 | 42 | 4.20 |
| 1 | 0.5 | 1 | 0.5 | 0.50 |
| 7 | 2 | 3 | 14 | 4.67 |

A zero topic count or negative hours should fail argument validation before execution. The tool itself does not access the filesystem, network, or credentials.

## Next exercises

1. Explain the TypeBox schema and tool result structure.
2. Trace the tool call through packages/agent/src/agent-loop.ts.
3. Add topic weights and test that allocations sum to total time.
4. Run the repository checks and tests before considering any upstream contribution.

References: [Minimal hello tool](../packages/coding-agent/examples/extensions/hello.ts), [extension docs](../packages/coding-agent/docs/extensions.md), [contribution guidelines](../CONTRIBUTING.md).
