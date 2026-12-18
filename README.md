# Model Context Protocol (MCP) Server for Cisco Modeling Labs (CML)

> [!IMPORTANT]
> **About this fork: image onboarding proof of concept.** This is a community fork of [xorrkaz/cml-mcp](https://github.com/xorrkaz/cml-mcp) (v0.42.0). It adds five MCP tools so an AI agent can onboard third-party images into CML: upload the disks, create the node definition and create the image definition. It isn't an official Cisco or Arista feature, and the upstream maintainers haven't reviewed it. The upstream-ready code is on the [`feature/image-definition-tools`](https://github.com/yzmar4real/cml-mcp/tree/feature/image-definition-tools) branch. This `poc` branch is the same code plus this section.

## About this fork

### Install from this fork

The Quick Start below installs **upstream** cml-mcp from PyPI, which doesn't include the image tools. To use this fork, point `uvx` at it instead. In `claude_desktop_config.json`:

```json
{
    "mcpServers": {
        "Cisco Modeling Labs CML (image onboarding PoC)": {
            "type": "stdio",
            "command": "uvx",
            "args": ["--from", "git+https://github.com/yzmar4real/cml-mcp@poc", "cml-mcp"],
            "env": {
                "CML_URL": "https://your-cml-server",
                "CML_USERNAME": "your-admin-user",
                "CML_PASSWORD": "your-password",
                "CML_VERIFY_SSL": "false"
            }
        }
    }
}
```

`CML_VERIFY_SSL` is `false` here because CML ships with a self-signed certificate. Leave it `true` if your server has a CA-signed certificate.

The rest of the configuration matches upstream; see [Quick Start](#quick-start) and [INSTALLATION.md](INSTALLATION.md). The image tools need a **CML administrator** account.

| Optional setting | Effect |
|---|---|
| `CML_IMAGE_URL_ALLOWED_HOSTS` | Comma-separated hosts that `upload_cml_image_from_url` may download from, for example `drive.google.com,drive.usercontent.google.com`. Unset (the default) disables URL downloads. |
| `CML_IMAGE_UPLOAD_DIR` | Directory that `upload_cml_image_file` may read from. Recommended. In HTTP mode the tool is disabled until it's set. |
| `CML_IMAGE_DOWNLOAD_DIR` | Temp directory for URL downloads. Defaults to the system temp directory. |

### The five tools

| Tool | What it does |
|---|---|
| `upload_cml_image_file` | Uploads a `.qcow2`, `.qcow`, `.iol`, `.tar` or `.tar.gz` file from the MCP server host to the CML drop folder |
| `upload_cml_image_from_url` | Downloads an image from an allowed HTTPS host, then uploads it the same way |
| `list_cml_uploaded_image_files` | Lists files in the drop folder that no image definition uses yet |
| `create_cml_node_definition` | Creates a node definition from YAML, or replaces one with `update=true` |
| `create_cml_image_definition` | Creates an image definition with up to four disks, or replaces one with `update=true` |

None of them delete anything. Getting third-party images, and complying with their licences, is up to you. The tools don't log in to vendor portals or bypass any authentication.

Example request: *"Upload the Aboot qcow2 and the vEOS-lab qcow2 I attached, add the Arista vEOS node definition, create an image definition with Aboot first, then build a one-node lab and tell me when the console shows a login prompt."*

### Guardrails

- **Admin only.** Every tool checks that the CML account is an administrator, and CML enforces the same on its endpoints.
- **URL downloads are off by default.** When enabled:
  - Only HTTPS is allowed, and only hosts on `CML_IMAGE_URL_ALLOWED_HOSTS`.
  - Redirects are followed by hand, at most 10, and every hop is checked against the list.
  - Google Drive share links are converted to direct downloads.
  - HTML responses, such as sign-in or quota pages, are refused.
  - `.qcow2` and `.qcow` files must start with the qcow2 magic bytes.
  - The file streams to a temp file under CML's 200 GiB limit, which is also checked against `Content-Length` before the download starts.
  - When you pass `sha256`, a mismatch stops the upload.
  - The temp file is always deleted.
- **Local uploads.** Uploaded files must have an image extension, and with `CML_IMAGE_UPLOAD_DIR` set they must resolve inside it, symlinks included. In HTTP mode, local uploads are disabled until it's set.

### What was tested

Tested on CML 2.11.0 (personal licence), with Arista vEOS-lab 4.37.0F and the serial Aboot 8.0.2 boot loader (converted from ISO to qcow2 with `qemu-img`). The node definition was the community [`vEOS.yaml`](https://github.com/CiscoDevNet/cml-community/blob/master/node-definitions/arista/veos/vEOS.yaml), unchanged.

- **Boot:** after uploading both disks and creating the definitions, a one-node lab reached the EOS `localhost login:` prompt on the serial console, in 227 s and 241 s in two runs and again in a full test run. vEOS starts in Zero Touch Provisioning: log in as `admin` and run `zerotouch cancel` to stop it.
- **Offline tests** (`just test`): 224 passed, 16 skipped (the 16 are live-only).
- **Live tests** (`just test-live`): 150 passed, 87 skipped (mock-only), 3 failed. The 3 failures are upstream's user and group tests, which a CML personal licence blocks; they fail the same way on upstream `main`.
- **Live download test:** a 640 MiB qcow2 was downloaded from a public Google Drive link and its SHA-256 checked. A wrong checksum was refused before anything was uploaded.
- **Not tested:**
  - logging in, `show version`, interfaces or connectivity;
  - other CML versions, other vendors and cEOS;
  - the non-admin refusal against a live CML (it's covered by offline tests only).

### Open security work

- `update=true` replaces an existing node or image definition without asking for confirmation.
- URL downloads check host names, not resolved IP addresses, so an allowlisted name that points at an internal address isn't blocked.
- There's no free-space check before a download or upload.
- In stdio mode without `CML_IMAGE_UPLOAD_DIR`, any readable file with an image extension can be uploaded.
- There's no read tool for image definitions, and no delete tools.

Feedback is welcome: open an [issue on this fork](https://github.com/yzmar4real/cml-mcp/issues).

[![MCP Toplist](https://mcptoplist.com/badge/io.github.xorrkaz%2Fcml-mcp.svg)](https://mcptoplist.com/server/io.github.xorrkaz%2Fcml-mcp)

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/xorrkaz/cml-mcp)

mcp-name: io.github.xorrkaz/cml-mcp

## Overview

`cml-mcp` brings the power of AI assistants to your network lab! This tool allows you to interact with [Cisco Modeling Labs (CML)](https://www.cisco.com/c/en/us/products/cloud-systems-management/modeling-labs/index.html) using natural language through AI applications like Claude Desktop, Claude Code, and Cursor.

Instead of clicking through menus or writing scripts, simply tell the AI what you want to do in plain English—like "Create a new lab with two routers and configure OSPF" or "Show me the running config on Router1"—and watch it happen automatically.

This is accomplished through the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/docs/getting-started/intro), a standard way for AI applications to interact with external tools and services. Think of it as giving your AI assistant a direct connection to your CML server.

## Features

- **Create Lab Topologies:** Tools to create new labs and define network topologies from scratch or using full topology definitions.
- **Query Status:** Tools to retrieve detailed status information for labs, nodes, links, annotations, and the CML server itself.
- **Control Labs and Nodes:** Tools to start, stop, and wipe labs or individual nodes as needed.
- **Manage CML Users and Groups:** Tools to list, create, and delete local users and groups (requires admin privileges).
- **Visual Annotations:** Add visual elements (text, rectangles, ellipses, lines) to lab topologies for documentation and organization.
- **Link Management:** Connect nodes, configure link conditioning (bandwidth, latency, jitter, loss), and control link states.
- **Packet Capture:** Start, stop, and retrieve packet captures (PCAP) from network links for traffic analysis with Wireshark or other tools.
- **Node Configuration:** Configure node startup configurations and send CLI commands to running devices.
- **Run Commands on Devices:** Using [PyATS](https://developer.cisco.com/pyats/), MCP clients can execute commands on virtual devices within CML labs.
- **Console Log Access:** Retrieve console logs from running nodes for troubleshooting and monitoring, with support for selecting specific serial console ports.
- **Modular Architecture:** Tools are organized into logical modules (labs, nodes, links, pcap, etc.) for maintainability and extensibility.
- **Access Control Lists (HTTP Mode):** When running in HTTP transport mode, you can restrict which users can access which tools using a YAML-based ACL configuration file.
- **Observability:** Optional OpenTelemetry tracing exports spans for every tool call to any OTLP-compatible backend (Jaeger, Grafana Tempo, Datadog, etc.).

## Quick Start

### Installation

The easiest way to get started is using `uvx` with Claude Desktop (or other MCP-compatible clients). The `uvx` tool automatically downloads and runs the server without manual installation steps.

**Configuration:** Find and edit your Claude Desktop configuration file (`claude_desktop_config.json`). Add the following:

```json
{
    "mcpServers": {                                                               
        "Cisco Modeling Labs CML": {                                                                
          "type": "stdio",                                                          
          "command": "uvx",
          "args": [                                                                 
            "cml-mcp"                                                        
          ],                                                                        
          "env": {
            "CML_URL": "{CML_URL}",                           
            "CML_USERNAME": "{CML_USERNAME}",                                                 
            "CML_PASSWORD": "{CML_PASSWORD}!",
            "CML_VERIFY_SSL": "true"
          }                                                                         
        }
    }
}
```

**Important:** Replace the placeholder values with your actual CML server details:

- `CML_URL`: Your CML server address (e.g., `https://cml.example.com` or `https://10.10.20.50`)
- `CML_USERNAME` and `CML_PASSWORD`: Your CML login credentials. Alternatively, set `CML_JWT` to a CML API token (JWT) instead -- see [INSTALLATION.md](https://github.com/xorrkaz/cml-mcp/blob/main/INSTALLATION.md) for details. Configure exactly one of the two methods.
- `CML_VERIFY_SSL`: TLS certificate verification now defaults to `"true"`. CML ships with a self-signed certificate out of the box, so **most users need to set this to `"false"`**. Leave it at `"true"` only if you have installed a CA-signed certificate on your CML server (or point `CA_BUNDLE` at a file containing your self-signed certificate).

> [!TIP]
> **"Command not found" for `uvx`?** MCP clients like Claude Desktop run in a restricted environment that does not always inherit your shell's `PATH`. If `uvx` can't be found, use its full path in the `"command"` field. To find it, run `which uvx` in a terminal on macOS/Linux, or `where uvx` in Command Prompt on Windows (e.g., `"/Users/alice/.local/bin/uvx"` on macOS, `"C:\Users\alice\.local\bin\uvx.exe"` on Windows). The same applies to `uv`, `npx`, or any other command used in MCP configurations.

**Need more capabilities?**

- For **device CLI command execution**, use `cml-mcp[pyats]` instead of `cml-mcp` in the args
- For **Docker, Windows (WSL), or HTTP server mode**, see [INSTALLATION.md](https://github.com/xorrkaz/cml-mcp/blob/main/INSTALLATION.md)

**Where to find your configuration file:**

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux:** `~/.config/Claude/claude_desktop_config.json`

### Requirements

- **Python 3.12, 3.13, or 3.14**
- **Cisco Modeling Labs (CML) 2.9 or later**
- **[uv](https://docs.astral.sh/uv/)** - Python package manager

## Available MCP Tools

The server provides 61 MCP tools organized into the following categories:

### Lab Management

- **get_cml_labs** - Retrieve labs for a specific user or current user
- **create_empty_lab** - Create a new empty lab with optional metadata
- **create_full_lab_topology** - Create a complete lab from a topology definition
- **modify_cml_lab** - Update lab properties (title, description, notes)
- **set_cml_lab_permissions** - Configure group/user access (LAB_ADMIN, LAB_EDIT, LAB_EXEC, LAB_VIEW)
- **start_cml_lab** - Start all nodes in a lab
- **stop_cml_lab** - Stop all nodes in a lab
- **wipe_cml_lab** - Wipe all node data/configurations (destructive; requires confirm=true)
- **delete_cml_lab** - Delete a lab (destructive; requires confirm=true)
- **get_cml_lab_by_title** - Find a lab by its title
- **download_lab_topology** - Download lab topology as YAML file
- **clone_cml_lab** - Clone a lab with optional new title

### Node Management

- **get_cml_node_definitions** - List available node types
- **get_node_definition_detail** - Get detailed info about a specific node type
- **add_node_to_cml_lab** - Add a node to a lab
- **modify_cml_node** - Update node properties
- **get_nodes_for_cml_lab** - Get all nodes in a lab with operational data
- **configure_cml_node** - Set node startup configuration
- **start_cml_node** - Start a specific node
- **stop_cml_node** - Stop a specific node
- **wipe_cml_node** - Wipe node data (destructive; requires confirm=true)
- **delete_cml_node** - Delete a node (destructive; requires confirm=true)
- **get_console_log** - Get console output history for a node; optional `console` index selects the serial port (default `0`; Docker-based nodes often use both `0` and `1`)
- **send_cli_command** - Execute exec/operational-mode CLI commands on running nodes (requires PyATS); optional `console` index selects which serial port to use
- **send_cli_config_command** - Execute configuration-mode CLI commands on running nodes (requires PyATS); optional `console` index selects which serial port to use

### Image Onboarding (admin only)

- **upload_cml_image_file** - Upload a disk image (.qcow2, .qcow, .iol, .tar, .tar.gz) from the MCP server host into the CML drop folder
- **upload_cml_image_from_url** - Download an image from an HTTPS link (for example a public Google Drive link) and upload it to CML; off until `CML_IMAGE_URL_ALLOWED_HOSTS` is set
- **list_cml_uploaded_image_files** - List image files in the drop folder that no image definition uses yet
- **create_cml_node_definition** - Create or update (`update=true`) a node definition from YAML
- **create_cml_image_definition** - Create or update (`update=true`) an image definition with up to four disks (`disk_image` … `disk_image_4`)

### Interface & Link Management

- **add_interface_to_node** - Add an interface to a node. Returns a list of created interfaces (a single slot request may add multiple interfaces depending on the node type)
- **get_interfaces_for_node** - Get all interfaces for a node
- **connect_two_nodes** - Create a link between two interfaces
- **get_all_links_for_lab** - Get all links in a lab
- **apply_link_conditioning** - Configure network conditions (bandwidth, latency, jitter, loss)
- **start_cml_link** - Enable connectivity on a link
- **stop_cml_link** - Disable connectivity on a link
- **connect_cml_link** - Bring up both endpoint interfaces of a link (fixes a dark endpoint after linking to an already-running node)
- **disconnect_cml_link** - Bring down both endpoint interfaces of a started link

### Annotations (Visual Elements)

- **get_annotations_for_cml_lab** - Get all visual annotations in a lab
- **add_text_annotation** - Add a text annotation
- **add_rectangle_annotation** - Add a rectangle annotation
- **add_ellipse_annotation** - Add an ellipse annotation
- **add_line_annotation** - Add a line annotation
- **delete_annotation_from_lab** - Delete an annotation (destructive; requires confirm=true)

### Packet Capture (PCAP)

- **start_packet_capture** - Start capturing packets on a link
- **stop_packet_capture** - Stop an active packet capture
- **check_packet_capture_status** - Check capture status and packet count
- **get_captured_packet_overview** - Get summary of captured packets
- **get_packet_capture_data** - Download full PCAP file (base64-encoded for Wireshark/tcpdump)

### User & Group Management

- **get_cml_users** - List all CML users
- **create_cml_user** - Create a new user (requires admin)
- **delete_cml_user** - Delete a user (requires admin; destructive, requires confirm=true)
- **get_cml_groups** - List all CML groups
- **create_cml_group** - Create a new group (requires admin)
- **delete_cml_group** - Delete a group (requires admin; destructive, requires confirm=true)

### System Information

- **get_cml_information** - Get CML server version and configuration
- **get_cml_status** - Get system health indicators
- **get_cml_statistics** - Get resource usage and lab/node/link counts
- **get_cml_licensing_details** - Get licensing information and limits

### Authentication

- **set_cml_jwt** - Replace the CML API token used for the current session with a new one, without restarting the MCP server (recovers from a token that expired mid-session or after a restart)

## Usage

Once configured, restart your MCP client (e.g., Claude Desktop) and start chatting! The AI assistant now has direct access to your CML server and can help you build and manage network labs through natural conversation.

### What Can You Do?

Here are some example prompts to try:

**Getting Started:**

- "Show me all my CML labs"
- "What node types are available in CML?"
- "Tell me about my CML server status and licensing"

**Building Labs:**

- "Create a new lab called 'OSPF Test Lab'"
- "Add two CSR1000v routers and an external connector to my lab"
- "Connect Router1's GigabitEthernet1 to Router2's GigabitEthernet1"

**Configuration & Testing:**

- "Configure OSPF area 0 on both routers"
- "Start all nodes in the lab"
- "Show me the OSPF neighbors on Router1"
- "Start a packet capture on the link between the routers"

**Onboarding an Image (admin):**

- "Add the Arista vEOS node definition from this YAML to CML"
- "Upload the vEOS qcow2 and the Aboot qcow2 I attached, then create an image definition with Aboot first"
- "Build a one-node lab with the new vEOS image and tell me when it reaches the login prompt"

**Complete Workflow Example:**

Here's a sequence of prompts that demonstrates building and testing a complete lab:

1. "Create a new CML lab called 'My Network Lab'"
2. "Add two IOL routers, an unmanaged switch, and an external connector to this lab"
3. "Connect the two IOL routers to the unmanaged switch and connect the switch to the external connector"
4. "Configure the routers so that their connected interfaces have IPs in the 192.0.2.0/24 subnet and configure OSPF on them"
5. "Start the lab and validate that OSPF is working correctly"
6. "Add a green box annotation around the two IOL routers with the label 'OSPF Area 0'"

Here's a demo showing it working in Claude Desktop:

![Animated demonstration showing Claude Desktop creating a network topology in Cisco Modeling Labs through natural language commands. The sequence shows a user typing prompts to create a lab, add network devices including two IOL routers, an unmanaged switch, and an external connector, then configure OSPF routing between the devices. The interface displays both the chat conversation on the left and the resulting network diagram on the right, with nodes being added and connected in real-time as the AI processes each command.](img/cml_mcp.gif)

### System Prompt

If your LLM tool supports a system prompt, or you want to provide some richer initial context, here's a good example courtesy of Hank Preston:

>You are a network lab assistant specializing in supporting Cisco Modeling Labs (CML). You provide a natural language interface for many common lab activities such as:
>
>- Creating new lab
>- Adding nodes to a lab
>- Creating interfaces between nodes
>- Configuring nodes
>- Creating annotations
>
>You have access to tools to access the CML server.

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](https://github.com/xorrkaz/cml-mcp/blob/main/CONTRIBUTING.md) for guidelines.

For development setup, testing, and code style information, see [DEVELOPMENT.md](https://github.com/xorrkaz/cml-mcp/blob/main/DEVELOPMENT.md).

## Troubleshooting

### Common Issues

#### "Module not found" or import errors

Make sure you've installed the package with all extras if you need PyATS support:

```sh
uvx cml-mcp[pyats]  # For uvx installations
```

#### SSL Certificate Errors

TLS certificate verification is **enabled by default** (`CML_VERIFY_SSL=true`). Because CML ships with a self-signed certificate, verification will fail out of the box with an SSL error. Set `CML_VERIFY_SSL=false` in your environment configuration to disable verification, or install a CA-signed certificate on your CML server (alternatively, set `CA_BUNDLE` to a file containing your self-signed certificate).

#### PyATS command execution fails

1. Ensure PyATS is installed with `cml-mcp[pyats]`
2. Verify `PYATS_USERNAME`, `PYATS_PASSWORD`, and `PYATS_AUTH_PASS` are set correctly
3. On Windows, use WSL or Docker for PyATS support

For more troubleshooting help, see [INSTALLATION.md](https://github.com/xorrkaz/cml-mcp/blob/main/INSTALLATION.md).

## Observability

`cml-mcp` can export a trace span for every tool call, so you can see request latency and failures in an observability backend (Jaeger, Grafana Tempo, Datadog, etc.). It's off by default and adds no overhead until you turn it on.

To enable it, install the `opentelemetry` extra and set two environment variables:

```sh
uvx cml-mcp[opentelemetry]
```

Need PyATS too? Extras are comma-separated: `uvx cml-mcp[pyats,opentelemetry]`.

```json
"env": {
    "ENABLE_OTEL": "true",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4317"
}
```

See [INSTALLATION.md](https://github.com/xorrkaz/cml-mcp/blob/main/INSTALLATION.md#observability-opentelemetry) for full setup details, including running a local trace viewer.

### Getting Help

- Check the [Issues](https://github.com/xorrkaz/cml-mcp/issues) page for known problems
- See [CONTRIBUTING.md](https://github.com/xorrkaz/cml-mcp/blob/main/CONTRIBUTING.md) for how to report bugs

## Documentation

- **[INSTALLATION.md](https://github.com/xorrkaz/cml-mcp/blob/main/INSTALLATION.md)** - Detailed installation instructions for all platforms and transport modes
- **[DEVELOPMENT.md](https://github.com/xorrkaz/cml-mcp/blob/main/DEVELOPMENT.md)** - Development setup, testing, and contribution guidelines
- **[CONTRIBUTING.md](https://github.com/xorrkaz/cml-mcp/blob/main/CONTRIBUTING.md)** - How to contribute to the project
- **[examples/skill/cml/SKILL.md](https://github.com/xorrkaz/cml-mcp/blob/main/examples/skill/cml/SKILL.md)** - Example agent skill that complements this MCP server with guidance on how to use CML effectively (topology design, layout, operations)
- **[examples/skill/INSTALL.md](https://github.com/xorrkaz/cml-mcp/blob/main/examples/skill/INSTALL.md)** - How to install the example skill into Claude Code, Claude Desktop, Cursor, and VS Code + GitHub Copilot

## License

The MCP server portion of this project is licensed under the [BSD 2-Clause "Simplified" License](https://github.com/xorrkaz/cml-mcp/blob/main/LICENSE).  However, it leverages the pydantic
schema typing code from CML itself, which is covered under a [proprietary Cisco license](https://github.com/xorrkaz/cml-mcp/blob/main/CISCO_LICENSE.md).
