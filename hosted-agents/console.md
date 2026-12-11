---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://platform.kimi.ai/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://platform.kimi.ai/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Using the Console

> Use the Kimi Hosted Agents console to configure agents, triggers, skills, plugins, sessions, environments, vaults, memory stores, and files.

The [Console](https://platform.kimi.ai/console/hosted-agents/resources) provides a web interface for configuring resources, running tasks, and inspecting outputs. To call the REST API directly, see [Quickstart](quickstart.md#run-your-first-task); to manage resources in natural language from an AI coding assistant, see [kha CLI](kha.md).

The typical workflow is to create an agent, attach skills and plugins as needed, prepare an environment, optionally configure vaults and memory stores, and start a session. To run tasks on a schedule, configure a trigger.

## Resource pages in the Console

### Templates

The **Templates** page lists preconfigured official templates, such as **PPT Assistant** and **Financial Research & Modeling Assistant**. Each card lists the included skills and plugins with counts, and shows a **Preset prompt** tag when a preset prompt is included.

![Agent templates page: click Use template on a card or Create from scratch in the top-right corner](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/agent-templates.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=131ef4c592e44e4f0b3f833f00199539)

Click **Use template** on a card to start with a prefilled configuration, or click **Create from scratch** in the top-right corner to start from a blank configuration (you can also click **New agent** on the **Agents** page). Templates prefill the prompt, skills, and plugins, which you can modify before saving. On the **New agent** page:

1. Enter a **Name** and select a **Model** in **Form view**, and optionally add a **Description** and **System prompt**. Switch to **Raw config** to inspect or edit the underlying configuration directly.
2. Add multi-agent delegation, skills, plugins, built-in tools with permission policies, and MCP servers as needed for your task; see [Create and Manage Agents](agents.md) for detailed configuration options.
3. Click **New agent** in the top-right corner to save the agent. You can copy its agent ID from the agent details page when creating sessions or calling the API.

![New agent form: fill in basic information in Form view or switch to Raw config](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/new-agent-form.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=239db3ffec90626880741c4f8e2ce8f4)

### Agents

The **Agents** page displays a table with each agent's ID, name, model, scope, status, creation time, and last update. You can search by name or ID and filter by scope. Click **New agent** in the top-right corner to open the [agent creation form](#templates). Official agents carry an **Official** badge, while agents created in your project carry a **Project** badge.

![Agents list page: click New agent in the top-right corner](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/agent-list.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=c00a2782e423b6f630a916921ea65df4)

Click an agent's row to open its details page, which includes four tabs:

* **Configuration**: Inspect the agent's **Basic information** (name, model, description, and system prompt) and capabilities in **Form view** or **Raw config**. Use the **Version** dropdown to view previous versions. For project agents, saving edits creates a new immutable version without modifying previous versions; official agents are read-only. Existing sessions continue using the version frozen when they were created—start a new session to use an updated version.

  ![Agent details page: Configuration tab with version selector and Form view / Raw config toggle](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/agent-detail.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=e8da302882c0cd07ca0359a5617588d3)

* **Sessions**: View sessions started with this agent.

* **Deployments**: View triggers and scheduled deployments associated with this agent; see [Run Agents with Triggers](triggers.md).

* **Observability**: View usage and run metrics for this agent.

### Triggers

Use the **Triggers** page to run agents on a schedule or manually on demand. For all trigger fields and options, see [Run Agents with Triggers](triggers.md).

The trigger list displays each trigger's ID, name, agent, schedule, status, and creation time. You can search by trigger ID or name, filter by agent and status, and choose whether to include archived triggers.

Click **New trigger** to open the creation dialog:

* Enter a **Trigger name**, select an **Agent** and **Environment**, and choose a **Session mode** (**New session per run** by default; when reusing a session, new runs are skipped while the previous run is in progress).
* Optionally attach up to 16 **Credential vaults**.
* Set the **Frequency**, **Run time**, and **Timezone**. The dialog shows the generated cron expression and the **Next 5 runs** so you can verify the schedule.
* Optionally enter an **Initial message**—the prompt delivered on each run, shown as **Message** on the trigger details page.

Click **New trigger** to save. Scheduling starts as soon as the trigger is created.

![New trigger dialog: select an agent, environment, session mode, credential vaults, and schedule](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/new-trigger.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=fb5e8ac9656b4c030d3b47983cf2bf01)

Click a trigger's row to open its details page, where you can inspect its **Message** (the prompt sent on each run) and **Configuration** (agent, environment, schedule, agent version, session mode, time zone, and source). Click **Run now** in the top-right corner to start a run immediately, or open the **...** menu next to it to pause, resume, or archive the trigger. Paused triggers can still be run manually; when resumed, scheduled runs continue from the current time without backfilling runs missed while paused.

The **Runs** section below lists each run's ID, start time, trigger method, status, version, and session ID. You can search by run ID or session ID and filter by trigger method and result.

![Trigger details page: Message, Configuration, and Runs sections](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/trigger-detail.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=53120d9016ad4bf6c33fb6e97331c5b6)

On the details page for managed triggers created by Dreams, only **Run now** is available; to change the configuration, go to the corresponding memory store.

### Skills

The **Skills** page lists each skill's ID, name, scope, status, latest version, and last update. You can search skills and filter by category and scope.

Click **Upload skill** to add a project skill, then attach it when creating or configuring an agent. Official skills are read-only in the console. For versioning and usage details, see [Skills](skills.md).

![Skills list page: click Upload skill in the top-right corner](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/skill-list.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=c02a2dae8853f6ddb0a83496da6c14bf)

### Plugins

The **Plugins** page lists official plugins as cards that you can browse by category, including **Featured**, **Finance**, **Productivity**, **3D Creation**, **Developer Tools**, and **Learning**. Each plugin card shows its name, summary, and the number of included skills or MCP servers. Click **Custom Plugin** in the top-right corner to open the plugin builder; project plugins appear under the **Custom** tab.

![Plugins catalog: browse official plugins by category or click Custom Plugin](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/plugin-directory.jpg?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=4e8312823d056fcb44f9408ffdc0fb37)

When creating an agent, you can select plugins from the official catalog and add them to the configuration. Check each plugin's details page for its specific capabilities and credential requirements. To create and manage custom plugins, see [Plugins](plugins.md#create-and-manage-custom-plugins).

### Sessions

The **Sessions** page lists each session's ID and title along with usage, creation time, and last update time. You can search by session ID or title, filter by agent and status, and choose whether to include archived sessions.

Click **Create session** to open the creation dialog:

**1. Select an agent and environment**

Optionally enter a **Session name**, then select the **Agent** and **Environment** for the session. Both are required; if you created a new environment, make sure its status is `Ready`.

**2. Attach optional resources**

Optionally attach **Vaults**, **Memory stores** (up to 8), and **Files**. When mounting memory stores, choose **Read-only** or **Read/Write** access for each store and optionally provide store-specific instructions (corresponding to `instructions` in the API). Memory store bindings and access permissions are fixed at session creation; see [Memory](memory.md).

**3. Create and monitor status**

Click **Create** to create the session and open its workspace, then send your first message in the workspace to start the task. You can also check the session status in the list—statuses include **Running**, **Idle**, **Stopping**, and **Terminated**.

![Create session dialog: select the agent and a Ready environment, then attach optional resources](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/create-session-ready.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=72debf96147e0db8b945d06d4e5981c3)

#### Session workspace

Click a session's row in the **Sessions** list to open its workspace. The header shows the session status, bound agent and environment, and token usage. The center pane displays the execution trace, including tool calls, thinking steps, and agent replies. Use **Search this thread** to find earlier messages or **Inspector** to inspect run details, and enter follow-up tasks in the **Send a message** box at the bottom.

The right panel contains five tabs:

* **Session**: View **Basics**—ID, status, name, agent, environment, attached credential vaults and memory stores, and creation and update times.

  ![Session workspace: execution trace in the center and the Session tab Basics on the right](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/session-workspace.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=1326c93ef3a02359d4da190cffb7313a)

* **Events**: Inspect the session event stream; see [Event Stream](event-stream.md) for event types and payloads.

* **Threads**: View the coordinator thread and any child threads created during multi-agent delegation; see [Multi-Agent Orchestration](multiagent-orchestration.md).

* **Files**: Browse the session working directory file tree, including intermediate files. Files generated by the agent are saved in the `output` folder—click any file to download it.

* **Artifacts**: View and download files explicitly delivered by the agent. Delivered artifacts also appear on the project-level **Artifacts** page.

When creating sessions via the API, you also send an initial message event to start task execution; see [Create a Session](sessions.md).

### Environments

The **Environments** page displays each environment's ID, name, status, scope, creation time, and update time. You can search environments, filter by scope and status, and choose whether to include archived environments.

Click **New environment** to create an environment. In the dialog, select an **Execution mode** (**Cloud hosted** is managed by the platform and ready to use by default; **Self-hosted** runs workers on your own infrastructure), enter a **Name**, and optionally configure a description, **Packages**, **Network** access (including proxies), and a **Setup script**, then click **New environment** to save. After creating or updating a cloud environment, wait until its status changes to `Ready` before selecting it for a session. For detailed configuration options, see [Execution Environments](environments.md).

![New environment dialog: configure execution mode, packages, network, and setup script](https://mintcdn.com/moonshotai/b81JJZuO65bj5t55/assets/pics/console/new-environment.png?fit=max\&auto=format\&n=b81JJZuO65bj5t55\&q=85\&s=9fb286a196df8610e753f7ba221814a7)

To use a self-hosted environment, click an environment's row to open its details page and generate work keys on the **Worker** tab; see [Self-Hosted Environments](self-hosted-environments.md) for connection steps.

### Vaults

The **Credential vaults** page in the sidebar displays each vault's ID, name, status, creation time, and update time. You can search by name or ID, filter by status, and choose whether to include archived vaults.

Click **New credential vault** in the top-right corner, enter a **Name** in the dialog, and click **Create**. When a session needs access to external services, attach the vault in the **Create session** dialog; you can add credentials to the vault there, and the platform injects them during execution. Credential values are write-only and never shown in plaintext after creation—rotate the value to change it. See [Vaults](vaults.md) for details.

![Credential vaults page: click New credential vault in the top-right corner](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/credential-vault-list.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=c334a57f9b823f5996887bfdc41086d2)

![New credential vault dialog: enter a name and click Create](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/new-credential-vault.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=acad489bd64aa94d320386645e9ea9d9)

### Memory

The **Memory** page displays each memory store's ID, name, description, status, and last update time. You can search by name or memory store ID, filter by status, and choose whether to include archived stores.

Click **New memory store** to create a memory store and write its first memory file: enter a **Name**, optionally add a **Description**, enter a **File path** (nested folders are supported), then type the content directly in **Content** or click **Choose file** to upload a local file (up to 20 MB each). Click **Create** to save.

![Memory page: click New memory store in the top-right corner](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/memory-store-list.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=f48e698b34675719aa4fe4b1a907d504)

![New memory store dialog: name, optional description, file path, and initial content](https://mintcdn.com/moonshotai/b81JJZuO65bj5t55/assets/pics/console/new-memory-store.png?fit=max\&auto=format\&n=b81JJZuO65bj5t55\&q=85\&s=c16a8e4a4265618d41961866f8aefcbf)

Click a memory store's row to open its details page, where you can configure automatic consolidation and manage memory files:

* Open the **...** menu in the top-right corner to update the store's name and description, click **Duplicate memory store** to create a new store populated with all current memory files (excluding version history), or click **Archive** to make the store read-only so it can no longer be mounted to new sessions.

* In the **Dreaming** section, click **Configure** to open the **Configure Dreaming** dialog:

  ![Memory store details page: Dreaming section and Files list](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/memory-store-detail.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=bd8a0e7b4813f42e6bd4c1105ccedd55)

  * Under **Trigger conditions**, enable **Changed sessions** (runs after 1–100 changed sessions) and/or **Daily schedule** (`HH:mm` in an IANA time zone). Dreams start when either condition is met.
  * Select a **Dream agent** (**Official Dream Agent** is used by default) and an **Environment** (required when any trigger condition is enabled; the triggered session mounts this memory store read-write).

  ![Configure Dreaming dialog: trigger conditions, Dream agent, and environment](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/configure-dreaming.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=e8da0f67cada76948308ddc5c83bed8c)

  Click **Save configuration**. Saving creates a new configuration version. See [Dreams](dreams.md) for details.

* In the **Files** section, click **Add memory** to write new files. The table lists each file's path, size, and last update time, with actions to download or delete existing files.

For file versioning, rollback, and additional memory store capabilities, see [Memory](memory.md).

### Files

In enterprise organizations, the **Files** page under **Project** in the sidebar manages project-level files for document parsing, images, videos, and batch inference inputs. Each file can be up to 100 MB, and the total project capacity is 10 GB; current usage is shown at the top-right of the file list.

The page provides three tabs: **Hosted Agents**, **Input file**, and **Batch output**. On the **Hosted Agents** tab, click **Upload file** to upload a local file, search files by file name, or select files to delete them. The table displays each file's ID, file name, size, purpose, status, and creation time.

![Files page: Hosted Agents tab with Upload file, search, and storage usage](https://mintcdn.com/moonshotai/FL7PBJefHbDvSkaP/assets/pics/console/file-list.png?fit=max\&auto=format\&n=FL7PBJefHbDvSkaP\&q=85\&s=b52becf24799e86896c7930e8d8a7a23)

Uploading a file does not automatically attach it to a session. Select uploaded files in the **Files** field when creating a session in the console, or attach additional files to an existing session via the API. For file purposes, parsing status, and API operations, see [Files](files.md).

## Next steps

> [card] [Create and manage sessions](sessions.md)
>
> Create sessions, bind resources, and send the initial message via the API.

> [card] [Inspect event streams and run status](event-stream.md)
>
> Subscribe to session events and monitor task execution.

> [card] [Configure scheduled triggers](triggers.md)
>
> Run agents on a recurring schedule or manually with triggers.

> [card] [Continue with kha CLI](kha.md)
>
> Run agents and manage resources from your coding assistant.
