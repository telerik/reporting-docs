---
title: Getting Started
page_title: Getting Started with the Telerik Reporting AI Coding Assistant
description: "Learn how to add and use the Telerik Reporting MCP Server as a Reporting AI coding assistant and code generator for better developer productivity. The Telerik Reporting MCP server provides proprietary context about Telerik Reporting to AI-powered software."
slug: ai-mcp-server
tags: telerik, reporting, ai, server, mcp, dotnet, coding assistant
published: True
position: 1
previous_url: /ai-coding-assistant/copilot-extension
reportingArea: General
components: [general]
---

# Telerik Reporting MCP Server

The Telerik Reporting [MCP (Model Context Protocol) server](https://modelcontextprotocol.io/introduction) enhances your AI-powered development experience by providing specialized context about Telerik Reporting.

This MCP server enables AI-powered IDEs and tools to generate more accurate, tailored code that leverages [Telerik Reporting](https://www.telerik.com/products/reporting.aspx) APIs.

You can ask complex questions about integrating Telerik Reporting in web applications, request specific implementations, and generate comprehensive code solutions.

## Prerequisites

To use the Telerik Reporting MCP Server, you need:

- [.NET 8+](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8/overview) SDK.
- A [Telerik user account](https://www.telerik.com/account/).
- An active [Telerik Reporting subscription license](https://www.telerik.com/purchase/individual/reporting.aspx).
- An application that uses the [Telerik Reporting](slug:telerikreporting/welcome-to-telerik-reporting!).
- An [MCP-compatible client (IDE, Code Editor, or App)](https://modelcontextprotocol.io/clients) that supports MCP tools. For example, the latest [Visual Studio 2026](https://visualstudio.microsoft.com/).

## Installation

Depending on your environment, you can install the Telerik Reporting MCP server in any of the following ways:

single command line sets up the MCP server for your IDE automatically:

```powershell
telerik mcp config reporting
```

This command automatically creates or updates the `.mcp.json` configuration file for all supported IDEs. You can also specify a target IDE with the `--ide` option (for example, `telerik mcp config reporting --ide vscode`). For more details, see [Telerik CLI - Install Reporting MCP Server](slug:reporting-telerik-cli#install-reporting-mcp-server).

```bash .NET 10
dnx Telerik.Reporting.MCP
```
```bash .NET 8/9
dotnet tool install -g Telerik.Reporting.MCP
```

Next, make sure the configuration in your `mcp.json` is [correct](#configuring-mcp-json), and then [add your Telerik license](#configuring-your-license).

### Configuring mcp.json

Use the settings in the following table to configure the Telerik Reporting MCP server in the [`mcp.json` file](https://code.visualstudio.com/docs/copilot/customization/mcp-servers) of your code editor. Select the correct value based on your development environment.

| Setting Name | .NET 10 Value                                | .NET 8/9 Value                                         |
| ------------ | -------------------------------------------- | ------------------------------------------------------ |
| Package Name | `"Telerik.Reporting.MCP"`                    | `"Telerik.Reporting.MCP"`                              |
| Type         | `"stdio"`                                    | `"stdio"`                                              |
| Command      | `"dnx"`                                      | `"dotnet"`                                             |
| Arguments    | `["Telerik.Reporting.MCP", "--yes"]`         | `["tool", "run", "telerik-reporting-assistant"]`       |
| Server Name  | `"telerik-reporting-assistant"`              | `"telerik-reporting-assistant"`                        |

### Configuring Your License

An active Telerik Reporting license is required to use the Telerik Reporting MCP server.

- When installing the MCP server by using the .NET tooling (`dnx` or `dotnet tool install`), the [license key file](slug:license-key) will be retrieved automatically if it is present in the default directory on your system (**%AppData%\Telerik\telerik-license.txt** on Windows and **~/.telerik/telerik-license.txt** on Linux).
- When using the .NET tooling, if your [license key file](slug:license-key) is not in the default directory, you can add the [license key file](slug:license-key) as an environment variable in the `mcp.json` file using one of the following options:

	<TabStrip><TabStripTab title="License File Path">
	{{source=CodeSnippets\Blazor\Docs\JSON\McpServerLicensePathEnvConfig.json region=McpServerLicensePathEnv}}
	</TabStripTab><TabStripTab title="License Key">
	{{source=CodeSnippets\Blazor\Docs\JSON\McpServerLicenseKeyEnvAltConfig.json region=McpServerLicenseKeyEnvAlt}}
	</TabStripTab></TabStrip>

> tip Using a license file path is _recommended_ unless you are sharing settings across different systems. Remember to [update the license key](slug:license-key#updating-your-license-key) when renewing.

## Visual Studio Configuration

> - Early Visual Studio 17.14 versions require the Copilot Chat window to be open when a solution loads for the MCP server to work properly.
> - For complete setup instructions, see [Use MCP servers in Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/mcp-servers).

The Telerik Reporting MCP server is available as a NuGet package: https://www.nuget.org/packages/Telerik.Reporting.MCP.

### Automatic Configuration through the Visual Studio UI

1. Open the Configure MCP server menu in Visual Studio
	- Open the [Visual Studio GitHub Copilot Chat](https://learn.microsoft.com/en-us/visualstudio/ide/visual-studio-github-copilot-get-started?view=vs-2022)
	- Click on the button at the bottom right corner to open the _Select tools_ context menu.
	- Click on the `+` button at the top right corner of the menu to open the _Configure MCP server_ menu.
	
	![Steps to open the Configure MCP server menu in the Visual Studio GitHub Copilot Chat](images/vs-autoinstall-open-mcp-configuration-menu.png)

1. Use the following values for the configuration fields:
	- In `Destination` select either _Global-Available in all solutions_ or _Solution-Available in this solution_.
	- For `Server ID` use _telerik-reporting-assistant_.
	- Select _stdio_ as `Type`.
	- The `Command (with optional arguments)` field should contain _dnx Telerik.Reporting.MCP --yes_.
	- Click on the `Save` button to preserve the configuration.
	
	![Steps to configure the MCP server in the Visual Studio](images/vs-autoinstall-configure-mcp-server.png)

1. Enable the `telerik-reporting-assistant` tool in the [Copilot Chat window's tool selection dropdown](https://learn.microsoft.com/en-us/visualstudio/ide/mcp-servers?view=vs-2022#configuration-example-with-github-mcp-server).

	The `telerik-reporting-assistant` tool should now appear in the _Select tools_ context menu. Check it to enable the Telerik Reporting AI Coding Assistant:
	
	![Enable the just added `telerik-reporting-assistant` tool in the Visual Studio](images/vs-autoinstall-enable-reporting-assistant.png)

### Manual Configuration

The steps below describe the sample procedure for configuring the Telerik Reporting MCP server in Visual Studio.

1. Add an `.mcp.json` file to either of the following locations:
	- For a workspace-specific setup, add the file to the solution's folder.
	- For a global setup, add the file to your user directory, `%USERPROFILE%` (for example, `C:\Users\YourName\.mcp.json`).

1. Add the following configuration to the `.mcp.json` file:

	<TabStrip><TabStripTab title=".NET 10">
	{{source=CodeSnippets\Blazor\Docs\JSON\McpServerConfig.json region=McpServerManualConfigNet10}}
	</TabStripTab><TabStripTab title=".NET 8/9">
	{{source=CodeSnippets\Blazor\Docs\JSON\McpServerConfig.json region=McpServerManualConfigNet89}}
	</TabStripTab></TabStrip>

1. Restart Visual Studio.
1. Enable the `telerik-reporting-assistant` tool in the [GitHub Copilot Chat's tool selection menu](https://learn.microsoft.com/en-us/visualstudio/ide/mcp-servers?view=vs-2022#configuration-example-with-github-mcp-server).

> warning **Known Issue: Hanging tool calls in Visual Studio**
> <br/> <br/> When using Telerik AI tools in Visual Studio, GitHub Copilot may: <br/>
>
> - **hang** during tool invocation;
> - show UI for a successful tool response, but actually **fail silently**;
> - continue generation without waiting for **parallel tool calls**.
>
> <br/> In these cases, the response may be generated but not provided to the Copilot Agent UI.
> <br/> <br/> This is a known issue in Visual Studio Copilot, not related to Telerik MCP servers or AI tools, and does not reproduce in VS Code.
> <br/> <br/>
> For more details, see the related Visual Studio Developer Community issue:  
> https://developercommunity.visualstudio.com/t/Copilot-stopped-working-after-latest-upd/10936456
> <br/> <br/>
> Microsoft has acknowledged the issue and marked it as **Fixed - Pending Release**. A future Visual Studio update is expected to resolve it.

### Telerik Visual Studio Extension Setup:

The `.mcp.json` file can be created and updated by using the [Telerik Visual Studio Extension](slug:reporting-integration-with-visual-studio) menu in Visual Studio.

![An image showcasing the available MCP-related functionalities of the Telerik Reporting VS extension](images/mcp-images/vs-reporting-mcp-extension.png)

The `Configure MCP Server Globally` option creates (or updates if existing) the global `%USERPROFILE%\.mcp.json` file and adds the Telerik Reporting server entry.

The `Configure MCP Server for Solution` option is visible only if you have a project opened in Visual Studio. The option creates (or updates if existing) the `.mcp.json` file in the solution directory.

The `Add/Update GitHub Copilot Instructions` option is visible only if you have a project opened in Visual Studio. The option creates (or updates if existing) a [copilot-instructions.md](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions?tool=visualstudio) file in the `.github\` folder of the solution (`\SolutionDir\.github\copilot-instructions.md`), which includes extra context that is automatically used with the prompt given to the Copilot chat in Visual Studio.

### Visual Studio Usage

After configuration and restart:

1. Open Copilot Chat.
1. Enable the `telerik-reporting-assistant` tool.
1. Grant permissions when prompted (_per session, workspace, or always_).

![An image demonstrating how to allow the usage of the Telerik Reporting MCP tool in the VS Copilot Chat](images/mcp-images/vs-allow-reporting-mcp-tool.png)

Start fresh sessions for unrelated prompts to avoid context pollution. You can check the Output pane of Visual Studio for diagnostics (select output from **GitHub Copilot**).

![An image demonstrating sample output from the GitHub Copilot Output window](images/mcp-images/vs-github-copilot-output.png)

## Visual Studio Code

> - Visual Studio Code 1.102.1 or later is required to use the Telerik Reporting MCP Server.
> - For complete setup instructions, see [Use MCP servers in Visual Studio Code](https://code.visualstudio.com/docs/copilot/chat/mcp-servers).

The basic setup in Visual Studio Code involves the following steps:

1. Enable [`chat.mcp.enabled`](vscode://settings/chat.mcp.enabled) in Visual Studio Code settings.
1. Create `.vscode/mcp.json` in your workspace root (or user folder for global setup).

	The settings below allow you to use the `#telerik-reporting-assistant` handle to call the Telerik Reporting MCP server. To use a custom handle, change the server name in the `mcp.json`.

	<TabStrip><TabStripTab title=".NET 10">
	{{source=CodeSnippets\Blazor\Docs\JSON\McpServerConfig.json region=McpServerVsCodeNet10}}
	</TabStripTab><TabStripTab title=".NET 8/9">
	{{source=CodeSnippets\Blazor\Docs\JSON\McpServerConfig.json region=McpServerVsCodeNet89}}
	</TabStripTab></TabStrip>

1. For global discovery, enable [`chat.mcp.discovery.enabled`](vscode://settings/chat.mcp.discovery.enabled) in `settings.json`:

	{{source=CodeSnippets\Blazor\Docs\JSON\McpServerConfig.json region=McpServerVsCodeEnableChat}}

1. Restart Visual Studio Code.

![Installed Reporting MCP Server in VS Code](images/installed-reporting-mcp-server-in-vs-code.png)

## Cursor

> For complete setup instructions, see [Model Context Protocol](https://cursor.com/docs/context/mcp).

Create a `.cursor/mcp.json` file in your workspace root (or user folder for global setup):

<TabStrip><TabStripTab title=".NET 10">
{{source=CodeSnippets\Blazor\Docs\JSON\McpServerConfig.json region=McpServerCursorNet10}}
</TabStripTab><TabStripTab title=".NET 8/9">
{{source=CodeSnippets\Blazor\Docs\JSON\McpServerConfig.json region=McpServerCursorNet89}}
</TabStripTab></TabStrip>

This enables you to call the MCP Server with the `#telerik-reporting-assistant` handle. To use a custom handle, change the server name in the `mcp.json`.

## Usage

> When switching between tasks and files, start a new session in a new chat window to avoid polluting the context with irrelevant or outdated information.

To use the Telerik Reporting MCP Server:

1. Choose your preferred mode and model.<br/>At the time of publishing, **Claude Sonnet 4** and **GPT-5** produce optimal results.
1. Start your prompt with `#telerik-reporting-assistant` (or with '#' followed by your [custom MCP server name](#configuration), if set):
1. Inspect the output and verify that the MCP server is used. Look for messages similar to the ones below:
	- Visual Studio: `Running telerik-reporting-assistant`
	- Visual Studio Code: `Running telerik-reporting-assistant`
	- Cursor: `Calling MCP tool telerik-reporting-assistant`

1. If the Telerik Reporting MCP server is not used even though it's installed and enabled, double-check the server name in your configuration and try rephrasing your prompt.
1. If requested, grant the Telerik Reporting MCP Server permissions to run for this session, workspace, or always.
1. Start fresh sessions for unrelated prompts to avoid context pollution.

### Improving Server Usage

**Determining the Reporting Area**: To better specify the context for each prompt, the MCP Server will attempt to determine the Telerik Reporting Area the prompt relates to. These areas represent the supported web frameworks and backend technologies, as listed below as pairs consisting of an identifier and a description:

- AngularWrapper - _Angular Report Viewer (wrapper of the HTML5 Report Viewer)_
- NativeAngular - _Native Angular Report Viewer (built with Kendo UI for Angular)_
- BlazorWrapper- _Blazor Report Viewer (wrapper of the HTML5 Report Viewer)_
- NativeBlazor - _Native Blazor Report Viewer (built with Telerik UI for Blazor)_
- HTML5 - _HTML5 Report Viewer (built with Kendo UI for jQuery)_
- React - _React Report Viewer (wrapper of the HTML5 Report Viewer)_
- RESTService - _Reporting REST Service for .NET Framework_
- RESTServiceCore - _Reporting REST Service for .NET Core/.NET 8+_
- General - _General question_

If the Reporting Area cannot be determined automatically, the MCP Server will display a dialog asking to pick the corresponding area in which the prompt falls in:

![A notification requesting input for the Reporting Area of the asked question](images/mcp-server-reporting-area-prompt.png)

After clicking on the 'Respond' button, the MCP Server will display a drop-down list with all the areas and wait for selecting the corresponding Reporting Area. If there is no applicable entry, please select the 'General' entry at the end of the list.

![Select a Reporting Area from the dropdown](images/mcp-server-select-reporting-area.png)

**Custom Instructions**: To increase the likelihood of the Telerik MCP server being used, or to call it without the need to mention "telerik-reporting" explicitly, add custom instructions to your AI tool:

- [GitHub Copilot custom instructions](https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot#about-repository-custom-instructions-for-github-copilot-chat)
- [Cursor rules](https://docs.cursor.com/context/rules)

### Sample Prompts

The following examples demonstrate useful prompts for the Telerik Reporting MCP Server:

- "`#telerik-reporting-assistant` Add a Native Angular Report Viewer to my Angular application."
- "`#telerik-reporting-assistant` Connect the Telerik Report Viewer to my Telerik Report Server instance."

> tip Visit the [Telerik Reporting Prompt Library](slug:ai-prompt-library) for more sample prompts.

### Usage Limits

A Telerik [Subscription](https://www.telerik.com/purchase.aspx?filter=web) or Trial license is required to use the Telerik Reporting AI Coding Assistant. 

Perpetual licenses do not include access, but you can [start a free trial](https://www.telerik.com/mcp-servers-reporting/thank-you) to evaluate it. 

See the [Usage Limits](slug:ai-coding-assistant#usage-limits) section for details.

### Connect to Local AI Model

You can use the Telerik Reporting MCP server with local large language models (LLMs):

1. Run a local model, for example, through [Ollama](https://ollama.com).
1. Use a bridge package like [MCP-LLM Bridge](https://github.com/patruff/ollama-mcp-bridge).
1. Connect your local model to the Telerik MCP server.

This setup allows you to use the Telerik AI Coding Assistant without cloud-based AI models.

### See Also

- [AI Coding Assistant Overview](slug:ai-coding-assistant)
- [Telerik Reporting Prompt Library](slug:ai-prompt-library)
- [Telerik Blazor MCP Server](https://www.telerik.com/blazor-ui/documentation/ai/mcp-server)
