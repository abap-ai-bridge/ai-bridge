# ABAP AI Bridge

Connects an SAP system with AI, in both directions and in ABAP. No other server is needed:

1. **An AI client uses your SAP system.** Somebody asks Claude Code "Which orders does customer 17 have?". The client calls a tool in the SAP system through [MCP](https://modelcontextprotocol.io) and gets only the orders that this user may see.
2. **ABAP uses a language model.** Your program asks a question, and the model uses the same tools to answer it.

A tool is a small, described piece of your system: reading a CDS view, releasing a purchase order, or your own ABAP code. You decide which tools exist and who may use them. Every call runs with the authorizations of the user. An audit table records the calls, and you can set per tool group how much.

**Status, January 2027:** in development, not for production. So far everything in ABAP has run on one kind of system only, the ABAP Cloud Developer Trial 2023 (ABAP Platform 2023, `SAP_BASIS` 7.58). See [What is tested](#what-is-tested).

## How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-dark.svg">
  <img src="docs/images/architecture-light.svg" alt="Direction 1: an AI client calls the HTTP entry point in the SAP system, which passes the call to the MCP server and on to the tools. Direction 2: your ABAP program starts the agent, which asks a language model through a destination and uses the same tools. The tools read and change your data. MCP server, agent and tools are the shared core. HTTP entry point, destination and maintenance depend on your system. Optionally the edge stands between AI client and SAP system, with sign-in, rules and a log.">
</picture>

The shared core is the same everywhere. Only the outer parts depend on the release: how a call gets in, how ABAP reaches a model, and how you maintain the settings.

**Optional: the edge.** [ai-bridge-edge](https://github.com/abap-ai-bridge/ai-bridge-edge) is an MCP server in front of SAP that runs on your own computer or in your network. People sign in with Google or Microsoft Entra ID, and every call still runs in SAP as their own user. It connects several SAP systems, blocks tools, limits by rules who may use which tool, and keeps its own log. It can only take rights away, never grant them. It can also turn the entities of your OData services into tools, for reading and writing. These calls do not pass through the bridge in SAP, so the service itself must check the authorizations, and only the edge logs them. They are off until somebody switches them on and names them in a rule. The edge needs `SAP_BASIS` 7.56 or higher.

## Which edition do you need?

| | S/4HANA from 2023 on | Older systems from 7.50 on | Only ABAP Cloud (BTP, Public Cloud, or your own rule) |
| --- | --- | --- | --- |
| **Start here** | **[ai-bridge-s4-install](https://github.com/abap-ai-bridge/ai-bridge-s4-install)** | **[ai-bridge-legacy-install](https://github.com/abap-ai-bridge/ai-bridge-legacy-install)** | **[ai-bridge-cloud-install](https://github.com/abap-ai-bridge/ai-bridge-cloud-install)** |
| AI client calls tools | yes | yes | yes |
| ABAP asks a model | yes | yes | not yet |
| Maintenance | Fiori apps | reports in SAP GUI | Fiori apps |
| Has it run there? | on the trial 2023, not on an S/4HANA system | never | never |

These repositories contain no code. Each describes the complete installation for one kind of system. To try the bridge with sample data, add [ai-bridge-demo-install](https://github.com/abap-ai-bridge/ai-bridge-demo-install) afterwards, in a sandbox or training system from 2023 on.

## Where to go next

| You want to | Read |
| --- | --- |
| build your first tool | [Your first own tool in under one hour](https://github.com/abap-ai-bridge/ai-bridge-mcp/blob/main/docs/first-tool.md) |
| connect an AI client | [Connect an MCP client](https://github.com/abap-ai-bridge/ai-bridge-mcp#connect-an-mcp-client) |
| let ABAP ask a model | [ai-bridge-agent](https://github.com/abap-ai-bridge/ai-bridge-agent), then the [setup of destination and key](https://github.com/abap-ai-bridge/ai-bridge-onprem#setup) |
| use a custom entity as a tool | [Create a tool on a custom entity](https://github.com/abap-ai-bridge/ai-bridge-fiori/blob/main/docs/maintenance-app.md#create-a-tool-on-a-custom-entity) |
| keep servers that you built with the library mcp2 | [Use existing servers built with mcp2](https://github.com/abap-ai-bridge/ai-bridge-base/blob/main/docs/mcp2.md) |
| write a tool that changes data | [Writing tools on RAP business objects](https://github.com/abap-ai-bridge/ai-bridge-fiori#writing-tools-on-rap-business-objects) |
| create tools from an existing service definition | [Create tools from a service definition](https://github.com/abap-ai-bridge/ai-bridge-fiori/blob/main/docs/maintenance-app.md#create-tools-from-a-service-definition) |
| maintain tools and access in the app | [Guide to the maintenance app](https://github.com/abap-ai-bridge/ai-bridge-fiori/blob/main/docs/maintenance-app.md) |
| see it with example questions | [Demo scenarios](https://github.com/abap-ai-bridge/ai-bridge-demo/blob/main/docs/scenarios.md) |
| let people sign in with Google, or connect several SAP systems | [Set up the edge](https://github.com/abap-ai-bridge/ai-bridge-edge#set-up) |
| let people sign in with Microsoft Entra ID, not tested yet | [At the edge](https://github.com/abap-ai-bridge/ai-bridge-edge/blob/main/docs/entra-id.md) or [directly at SAP](https://github.com/abap-ai-bridge/ai-bridge-mcp/blob/main/docs/oauth-entra.md) |
| use an OData service as a tool | [OData services](https://github.com/abap-ai-bridge/ai-bridge-edge#odata-services) |
| set how much is logged | [How much is logged](https://github.com/abap-ai-bridge/ai-bridge-base#how-much-is-logged) |
| ask a person before something is changed | [Confirmation before a change](https://github.com/abap-ai-bridge/ai-bridge-base#confirmation-before-a-change) |
| give the model instructions for a kind of work | [Skills](https://github.com/abap-ai-bridge/ai-bridge-base#skills) |
| show a result as a table in the chat | [Results as a table](https://github.com/abap-ai-bridge/ai-bridge-base#results-as-a-table-in-the-chat) |
| run long calls | [Long calls in the background](https://github.com/abap-ai-bridge/ai-bridge-base#long-calls-in-the-background) |
| hide real values from the model | [Data protection](https://github.com/abap-ai-bridge/ai-bridge-base#data-protection) |
| check the security | [What a call goes through](https://github.com/abap-ai-bridge/ai-bridge-base#what-a-call-goes-through) |

## Security in short

- **Nothing is open by default.** A tool must be released, assigned to an access point and allowed for the user by a role. A lock closes it at once.
- **Your authorizations decide about the data.** The access control (DCL) of the CDS view filters the rows, a RAP business object checks the user as always. A view without access control shows everything. The Fiori apps do not release a tool on such a view, the reports for older systems can only ask you to check it.
- **Some code must be checked by a person.** A custom entity has no access control, its query class must check the user. The app releases such a tool only after somebody has confirmed this. Tools from mcp2 and your own ABAP code show what the code returns, so read it first.
- **Writing must be allowed separately**, per access point and per role. Before a change the AI client asks the person, and you set [per tool](https://github.com/abap-ai-bridge/ai-bridge-base#confirmation-before-a-change) whether this is a must, can be left out, or takes place on a page in SAP. The question in the client protects against mistakes of the model, not against a manipulated client. When ABAP asks a model, its tools only read.
- **Data leaves the system.** What a tool returns goes to the AI client or the model, and so usually to its provider. For tools that ABAP gives to a model you can [replace real values by placeholders](https://github.com/abap-ai-bridge/ai-bridge-base#data-protection): the model sees `CUSTOMER_K7M2QX`, the person gets an answer with the real value. This is pseudonymization, not anonymization: amounts and dates can still give somebody away, and what a person types goes to the model as it is, unless your program names the values in it. It is off by default, switched on per toolset, and only for reading tools. AI clients do not see the tools of such a toolset. It has not run with a real model yet, so use demo data only.

## What is tested

| Checked | Result |
| --- | --- |
| Tools, authorizations and audit on ABAP Platform 2023 | run. Three users with different roles each saw only their own tools and data |
| Calls from Claude Code | run through a small local script. A direct HTTPS connection of a client is not tested, and signing in with OAuth from the client needs the edge |
| ABAP asks a model | runs with Claude. OpenAI is covered by unit tests only |
| Writing tools | run in the system with sample purchase orders, not yet in a call over HTTP |
| Fiori maintenance apps | run on ABAP Platform 2023. Importing their transport requests into another system is not tested |
| Reading tools from a service definition, created in the Fiori app | run on ABAP Platform 2023, also in the browser. Fields with leading zeros are not tested |
| Reading tools on custom entities | run on ABAP Platform 2023 |
| Kind and source of a tool with value help | run on ABAP Platform 2023 in the Fiori app. The screens of the SAP GUI report are not tested |
| How much is logged, per toolset and access point | run on ABAP Platform 2023. Not tested: the screens of the SAP GUI report, and real writing calls with the log switched off. The separate setting for the log of the edge is handed out by SAP with each tool, which ran there without a real HTTP call. That the edge follows it was tested only against a simulated SAP system |
| Placeholders instead of real values | run on ABAP Platform 2023. Not tested: a run with a real model, and the input screens in SAP GUI |
| Question before a change, approval on a page in SAP, skills, results as a table, calls in the background | unit tests and direct calls run on ABAP Platform 2023. **Not tested:** real calls over HTTP, a real AI client, the screens of app and SAP GUI, and the edge with a real SAP system |
| Servers built with mcp2 | registration, calls and errors run on ABAP Platform 2023 with the demo server of mcp2. Not tested: writing tools in SAP, a call by an MCP client, mcp2 in another software component |
| Edge | tested only against a simulated sign-in and a simulated SAP system. **Never run** with a real SAP system, real OData services, real Google accounts or Claude Code |
| Sign-in with Microsoft Entra ID | **never run** with a real tenant, neither at the edge nor directly at SAP. The guides follow the documentation of Microsoft |
| Installation with the descriptions above | **never run** |
| Releases from 7.50 to 7.57 | **never run**, syntax checked with [abaplint](https://abaplint.org) |
| ABAP Cloud | **never run**, syntax checked with abaplint |

Do you have an older release or a cloud system? Please try it in a sandbox and open an issue here with the release and the result.

## All repositories

| Repository | Content | Needed for |
| --- | --- | --- |
| [ai-bridge-base](https://github.com/abap-ai-bridge/ai-bridge-base) | tools, authorization, audit | everything |
| [ai-bridge-mcp](https://github.com/abap-ai-bridge/ai-bridge-mcp) | MCP protocol and server | AI client calls tools |
| [ai-bridge-agent](https://github.com/abap-ai-bridge/ai-bridge-agent) | the loop between model and tools | ABAP asks a model |
| [ai-bridge-fiori](https://github.com/abap-ai-bridge/ai-bridge-fiori) | HTTP entry point, maintenance apps, writing tools on RAP objects, reading tools on custom entities | from 2023 on, and ABAP Cloud |
| [ai-bridge-fiori-onprem](https://github.com/abap-ai-bridge/ai-bridge-fiori-onprem) | lets the app find all service definitions, custom entities and tool classes, also outside ABAP Cloud | from 2023 on, on-premise |
| [ai-bridge-onprem](https://github.com/abap-ai-bridge/ai-bridge-onprem) | destination and encrypted API key | ABAP asks a model, on-premise |
| [ai-bridge-legacy](https://github.com/abap-ai-bridge/ai-bridge-legacy) | HTTP entry point and maintenance in SAP GUI | older systems from 7.50 on |
| [ai-bridge-edge](https://github.com/abap-ai-bridge/ai-bridge-edge) | MCP server in front of SAP, in TypeScript: sign-in, several systems, rules, log, OData services as tools | optional, for AI clients |
| [ai-bridge-demo](https://github.com/abap-ai-bridge/ai-bridge-demo) | demos with invented data | presentations and training, not for production |
| [ai-bridge-user-admin](https://github.com/abap-ai-bridge/ai-bridge-user-admin) | tools for test users and roles | test systems, not for production |

The first prototype, [ai-bridge-pilot](https://github.com/abap-ai-bridge/ai-bridge-pilot), is replaced by base and mcp. Do not install it.

**Next:** complete the maintenance app (texts per language, audit). **Later:** a model connection for ABAP Cloud, placeholders for AI clients.

## License

Apache License 2.0
