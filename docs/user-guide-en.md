# CityDesign Remote Manager — User Guide

This guide covers public, user-facing information for the CityDesign Remote Manager web panel.

## 1. Sign in

Open the official [CityDesign Remote Manager](https://manager.citydesign.ir/) website and sign in. Enter credentials only on the official site.

## 2. Main areas

Depending on your account role and permissions, the navigation may include:

- **Dashboard:** A summary of devices, projects, sessions, and activity.
- **Infrastructure:** Registered devices and Runtime connection status.
- **Projects:** Projects available to your account.
- **DevOps Center:** Development and operations workflows when enabled.
- **Connectivity Center:** Supported service and assistant connections.
- **Activity & Approvals:** Requests that require review or approval.
- **Settings:** Personal settings and account options available to you.

## 3. Connect a device

1. Open the device or server enrollment area in the panel.
2. Select the target operating system.
3. Review the connection instructions shown by the panel.
4. Run the instructions only on a device you own or are authorized to administer.
5. Review the device details and requested permissions in the panel.
6. Approve the connection only when you recognize the device and understand the request.

Do not run enrollment commands from untrusted sources. Never share one-time enrollment codes or credentials in public messages, source repositories, or shared command history.

## 4. Devices and sessions

The Devices area shows connection status and general information about registered devices. The Sessions area shows active sessions and related activity.

If you do not recognize a device or no longer need its access, revoke it through the appropriate management controls.

## 5. Projects and files

You can access only projects and files made available to your account. Available actions depend on assigned permissions.

Before creating, editing, moving, or deleting a file:
- Verify the path and file name.
- Confirm the selected project and destination.
- Read the change summary and approval prompt.
- Do not approve an operation you do not understand.

## 6. AI assistant connections through MCP

The public MCP server address is:

`https://manager.citydesign.ir/mcp`

Dedicated client guides:

- [ChatGPT](integrations/chatgpt.md)
- [Claude](integrations/claude.md)
- [Salam](integrations/salam.md)

Create a separate connection for each assistant and grant only the permissions it needs. Remote MCP support depends on the client and its current capabilities.

### MCP permission names

Depending on the account and server configuration, permission names may include:

| Permission | General purpose |
|---|---|
| `read_system` | View general system information |
| `read_files` | View and read permitted files |
| `write_files` | Modify files when authorized and approved |
| `read_processes` | View processes |
| `control_processes` | Control processes when authorized |
| `manage_services` | Manage permitted services |
| `read_sessions` | View sessions |
| `disconnect_sessions` | Request session disconnection when authorized |

The actual permissions granted to a connection are determined by the panel and account policy.

## 7. Requests and approvals

Some actions may require human approval before execution.

1. Check the target device and project.
2. Read the operation type and affected resources.
3. Review warnings and possible consequences.
4. Approve only if you understand and authorize the request.

Approval does not guarantee that an operation completed successfully. Check the activity log or relevant page for the final result.

## 8. Account security

- Use a unique, strong password.
- Do not share credentials, tokens, or private keys.
- Use separate connections for different assistants and services.
- Revoke access that is no longer needed.
- Sign out when using a shared device.
- Do not publish confidential information or customer data in public reports or GitHub repositories.

## 9. General troubleshooting

**A device does not connect**
- Check internet access and reachability of the official website.
- Use the latest device-specific instructions shown in the panel.
- Record the displayed error without including tokens or confidential information.

**A page or tool is unavailable**
- Check your account role and permissions.
- The capability may not be enabled for your account or current release.

**An operation is waiting for approval**
- Open Activity & Approvals and review the request details.

**An AI assistant cannot connect**
- Check whether the client supports Remote MCP and the required authentication method.
- Verify the server URL.
- Read the guide for the specific client.

When contacting support, provide the approximate time, affected area, and error message. Never send passwords, tokens, private keys, or sensitive customer data.
