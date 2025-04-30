# Issue 1: Only show installed integrations in the settings sidebar and add integrations page.

## Issue Description 

**Issue:** https://github.com/outline/outline/issues/9028

In the current Outline settings UI, every available integration, whether installed or not, is listed directly in the sidebar. As more integrations are added, this sidebar becomes cluttered and difficult to navigate, and there is no single place to browse or discover new integrations. 

<img width="1512" alt="Screenshot 2025-04-30 at 14 28 36" src="https://github.com/user-attachments/assets/09b6c2cb-85a7-4a69-beb6-dfbdb5dbe8c0" />

This issue is a request for a feature to reorganize how integrations are presented in the settings interface. It proposes introducing a dedicated **Integrations page** that serves as a central hub where users can browse, install, and configure all available integrations via a grid of cards displaying each integration’s icon, name, brief description, status, and an Install/Configure button. The settings sidebar would be simplified to show only the integrations that are currently installed or active, with a single `“All Integrations”` link at the bottom that navigates to the new page. This redesign will declutter the sidebar, improve discoverability of integrations, and scale gracefully as new integrations are added.

## Requirements 

* As a user, I want the settings sidebar to display only the integrations I’ve installed, so I can focus on what’s relevant.
* As a user, I want an **“All Integrations”** link in the sidebar, so I can easily browse every available integration when I need to.
* As a user, I want a dedicated Integrations page listing every integration with an **icon**, **name**, **brief description**, **status** indicator (Installed/Not installed), and a clear **Install** or **Configure** button, so I can discover and manage integrations in one place.
* As a user, I want to be able to navigate to the integration’s installation or configuration page when clicking on its Install/Configure button, so I can complete the setup workflow seamlessly.
* As a user, I want the integrations UI to be easy to navigate and understandable, with clear labels and a consistent layout, so I can manage integrations without confusion.

## Source code files 
| File                                              | Purpose                                                                                          
|---------------------------------------------------|--------------------------------------------------------------------------------------------------|
| `app/hooks/useSettingsConfig.ts`                  | Defines and assembles the full settings menu configuration for the app’s sidebar navigation.     |
| `app/scenes/Settings/Integrations.tsx`            | Implements the standalone “Integrations” settings page as a React component.                     |
| `app/utils/PluginManager.ts`                      | Core registry and metadata manager for all integration plugins.                                   |
| `app/components/IntegrationCard.tsx`              | Renders individual integration cards (icon, name, description, status, and action button).        |
| `app/components/Sidebar/Settings.tsx`             | Renders the settings sidebar, including grouping and filtering of menu items.                     |
| `plugins/github/client/index.tsx`                 | Registers and configures the GitHub integration plugin.                                          |
| `plugins/googleanalytics/client/index.tsx`        | Registers and configures the Google Analytics integration plugin.                                |
| `plugins/matomo/client/index.tsx`                 | Registers and configures the Matomo analytics integration plugin.                                |
| `plugins/slack/client/index.tsx`                  | Registers and configures the Slack messaging integration plugin.                                 |
| `plugins/umami/client/index.tsx`                  | Registers and configures the Umami analytics integration plugin.                                 |
| `plugins/webhooks/client/index.tsx`               | Registers and configures the generic Webhooks integration plugin.                                |
| `shared/i18n/locales/en_US/translation.json`      | Stores English localization strings for UI labels and messages, including integrations text.     |



## Design of the fix
To describe the different behaviors from before and after the fix we will be using **UML sequence diagrams**:

### Before the fix: 

```mermaid
sequenceDiagram
    participant U as User
    participant R as Router
    participant SS as SettingsSidebar
    participant HC as useSettingsConfig
    participant PM as PluginManager
    participant IPC as PluginSpecificComponent
    participant API as IntegrationAPI

    %% User opens Settings
    U->>R: navigate("/settings")
    R->>SS: mount SettingsSidebar
    SS->>HC: useSettingsConfig()
    HC->>PM: PluginManager.getHooks(Hook.Settings)
    PM-->>HC: return all integration definitions
    HC-->>SS: return config items (includes every integration)
    SS-->>U: render sidebar links for all integrations

    %% User clicks the “Slack” link
    U->>SS: click sidebar link “Slack”
    SS->>R: navigate("/settings/integrations/slack")
    R->>IPC: mount PluginSpecificComponent for “slack”

    %% Fetch installation status on demand
    IPC->>API: POST /api/integration.list { service: "slack" }
    API-->>IPC: return []  or  [ { service: "slack", … } ]
    IPC-->>U: render Installation/configuration form based on the api response
```



### After the fix: 
```mermaid
sequenceDiagram
    participant U as User
    participant R as Router
    participant SS as SettingsSidebar
    participant HC as useSettingsConfig
    participant PM as PluginManager
    participant API as IntegrationAPI
    participant IP as IntegrationsPage
    participant PSC as PluginSpecificComponent

    %% User opens Settings
    U->>R: navigate("/settings")
    R->>SS: mount SettingsSidebar
    SS->>HC: useSettingsConfig()
    HC->>PM: PluginManager.getHooks(Hook.Settings)
    HC->>API: GET /api/integration.list
    API-->>HC: return active integrations for this team
    PM-->>HC: return all integration definitions
    HC-->>SS: return config items (only installed integrations + “All Integrations”)
    SS-->>U: render filtered sidebar links

    %% User clicks “All Integrations”
    U->>SS: click “All Integrations”
    SS->>R: navigate("/settings/integrations")
    R->>IP: mount IntegrationsPage
    IP->>HC: useSettingsConfig()
    HC->>PM: getHooks(Hook.Settings)
    HC->>API: GET /api/integration.list
    HC-->>IP: return full list with isActive flags
    IP-->>U: render cards for each integration

    %% User installs an integration
    U->>IP: click Install on Slack card
    IP->>API: POST /api/integration.install { service: "slack" }
    API-->>IP: 200 OK
    IP-->>U: update Slack card to “Installed”

    %% User configures an installed integration
    U->>IP: click Configure on Slack card
    IP->>R: navigate("/settings/integrations/slack")
    R->>PSC: mount PluginSpecificComponent
    PSC->>API: POST /api/integration.list { service: "slack" }
    API-->>PSC: return [{ …Slack config… }]
    PSC-->>U: render Slack configuration form
```


## Fix Source Code 


## Submit the fix
The fix was submitted under this PR: https://github.com/outline/outline/pull/9050




