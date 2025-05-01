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
    participant B as Browser
    participant R as Router
    participant SS as SettingsSidebar
    participant HC as useSettingsConfig
    participant PM as PluginManager
    participant IPC as PluginSpecificComponent
    participant API as IntegrationAPI

    %% Browser opens Settings
    B->>R: navigate("/settings")
    R->>SS: mount SettingsSidebar
    SS->>HC: useSettingsConfig()
    HC->>PM: PluginManager.getHooks(Hook.Settings)
    PM-->>HC: return all integration definitions
    HC-->>SS: return config items (includes every integration)
    SS-->>B: render sidebar links for all integrations

    %% Browser clicks the “Slack” link
    B->>SS: click sidebar link “Slack”
    SS->>R: navigate("/settings/integrations/slack")
    R->>IPC: mount PluginSpecificComponent for “slack”

    %% Fetch installation status on demand
    IPC->>API: POST /api/integration.list { service: "slack" }
    API-->>IPC: return [] or [ { data: { service: "slack", … }} ]
    IPC-->>B: render Installation/configuration form based on the api response
```



### After the fix: 
```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Router
    participant SS as SettingsSidebar
    participant HC as useSettingsConfig
    participant PM as PluginManager
    participant API as IntegrationAPI
    participant IP as IntegrationsPage
    participant PSC as PluginSpecificComponent

    %% Browser opens Settings
    B->>R: navigate("/settings")
    R->>SS: mount SettingsSidebar
    SS->>HC: useSettingsConfig()
    HC->>PM: PluginManager.getHooks(Hook.Settings)
    HC->>API: GET /api/integration.list
    API-->>HC: return active integrations for this team
    PM-->>HC: return all integration definitions
    HC-->>SS: return config items (only installed integrations + “All Integrations”)
    SS-->>B: render filtered sidebar links

    %% Browser clicks “All Integrations”
    B->>SS: click “All Integrations”
    SS->>R: navigate("/settings/integrations")
    R->>IP: mount IntegrationsPage
    IP->>HC: useSettingsConfig()
    HC-->>IP: return full list with isActive flags
    IP-->>B: render cards for each integration

    %% Browser clicks “Install” or “Configure” on Slack card
    B->>IP: click Install/Configure on Slack card
    IP->>R: navigate("/settings/integrations/slack")
    R->>PSC: mount PluginSpecificComponent for “slack”
    PSC->>API: POST /api/integration.list { service: "slack" }
    API-->>PSC: return [] or [ { data: { service: "slack", … }} ]
    PSC-->>B: render installation form  or  configuration form
```


## Fix Source Code 
The key changes for this issue were made to the following files:
1. `app/hooks/useSettingsConfig.ts`: Updated the `ConfigItem` type to include `description` and `isActive`, added logic to fetch active integrations and filter the sidebar accordingly, and injected an **“All Integrations”** entry into the configuration items.

```diff
   ImportIcon,
   ShapesIcon,
   Icon,
+  PlusIcon,
  } from "outline-icons";
+ import { Integrations } from "~/scenes/Settings/Integrations";
+ import useStores from "./useStores";
...
 export type ConfigItem = {
   name: string;
   path: string;
   icon: React.FC<ComponentProps<typeof Icon>>;
   component: React.ComponentType;
+  description?: string;
   enabled: boolean;
   group: string;
+  isActive?: boolean;
 };

 const useSettingsConfig = () => {
+  const { integrations } = useStores();

+  React.useEffect(() => {
+    void integrations.fetchAll();
+  }, [integrations]);

   const config = useComputed(() => {
     const items: ConfigItem[] = [
+      {
+        name: t("Install integration…"),
+        path: integrationSettingsPath("all"),
+        component: Integrations,
+        enabled: true,
+        group: t("Integrations"),
+        icon: PlusIcon,
+        isActive: true,
+      },
       // …existing items…
     ];

     // Plugins
     PluginManager.getHooks(Hook.Settings).forEach((plugin) => {
       const insertIndex = /* … */;
       items.splice(insertIndex, 0, {
         name: t(plugin.name),
         path: /* … */,
         component: plugin.value.component,
+        description: plugin.value.description,
         enabled: /* … */,
+        isActive: integrations.orderedData.some(
+         (integration) =>
+           integration.service.toLowerCase() === plugin.name.toLowerCase()
+         ),
         icon: plugin.value.icon,
       } as ConfigItem);
     });

     return items;
   }, [/* deps */]);
   return config.filter((item) => item.enabled);
 };

 export default useSettingsConfig;
```

2. `app/components/IntegrationCard.tsx`: The **new** integration Card component which includes the integrations' icon, name, brief description, status, and an Install/Configure button. 

```diff
+ import { ConfigItem } from "~/hooks/useSettingsConfig";
...
+ type Props = {
+  integration: ConfigItem;
+ };

+ function IntegrationCard({ integration }: { integration: ConfigItem }) {
+   const { t } = useTranslation();
+   return (
+     <Card>
+       <Flex justify="space-between" align="center">
+         <Flex align="center" gap={8}>
+           <integration.icon size={48} />
+           <Flex column gap={4}>
+             <Name>{integration.name}</Name>
+             {integration.isActive && <Status>{t("Connected")}</Status>}
+           </Flex>
+         </Flex>
+       </Flex>
+
+       <Description>{integration.description}</Description>
+
+       <Footer>
+         <Button as={Link} to={integration.path} neutral>
+           {integration.isActive ? t("Configure") : t("Install")}
+         </Button>
+       </Footer>
+     </Card>
+   );
+ }
+ export default IntegrationCard;

+ // styled components definitions here 
+ ... 

```

3. `app/scenes/Settings/Integrations.tsx`: The **new** Integrations page, it consumes `useSettingsConfig` and renders a responsive grid of integration cards.

```diff
+ // app/scenes/Settings/Integrations.tsx
+ import * as React from "react";
...

+ export function Integrations() {
+   const { t } = useTranslation();
+   let items = useSettingsConfig();
+ 
+   items = items.filter(
+     (item) =>
+       item.group === "Integrations" &&
+       item.enabled &&
+       item.path !== integrationSettingsPath("all")
+   );
+ 
+   return (
+     <Scene title={t("Integrations")}>
+       <Heading>{t("Integrations")}</Heading>
+       <Text type="secondary">
+         <Trans>
+           Enable and configure your favorite third-party integrations with
+           Outline.
+         </Trans>
+       </Text>
+ 
+       <CardsFlex gap={30} wrap>
+         {items.map((item) => (
+           <IntegrationCard key={item.path} integration={item} />
+         ))}
+       </CardsFlex>
+     </Scene>
+   );
+ }
+ 
+ const CardsFlex = styled(Flex)`
+   margin-top: 20px;
+   width: "100%";
+ `;
```

4. `app/components/Sidebar/Settings.tsx`: Added the logic to filter active integrations only in the settings sidebar. 

```diff
- const configs = useSettingsConfig();
+ let configs = useSettingsConfig();

+ // Only show installed integrations, keep "All Integrations" link
+ configs = configs.filter((item) =>
+   item.group === t("Integrations") ? item.isActive : true
+ );

  const groupedConfig = groupBy(configs, "group");
```

5. `app/utils/PluginManager.ts`: Updated the `PluginValueMap` type at the level of the `PluginManager` to include the description field. 

```diff
 export type PluginValueMap = {
 ...
   component: React.ComponentType<any>;
   icon: React.FC<IconProps>;
   enabled?: (team: Team, user: User) => boolean;
+  /** The description that will show on the plugins card. */
+  description?: string;
 };

```

6. plugins/*/client/index.tsx (e.g. plugins/slack/client/index.tsx): We added a new description property to each plugin. Below is the snippet from the Slack integration, a simmilar change was applied to every other plugin:

```diff 
   group: "Integrations",
   icon: Icon,
   component: React.lazy(() => import("./Settings")),
+  description:
+   "Surface and search your knowledge base directly in Slack, get /outline search, rich link previews, and automatic notifications on new 
+  or updated docs to keep conversations informed without switching apps.",
   enabled: (_, user) =>
     UserRole.Member, UserRole.Admin].includes(user.role),
   },
```

7. `shared/i18n/locales/en_US/translation.json`: Added new localization keys for the Integrations feature.

```diff
+ "Integrations": "Integrations",
+ "Install integration…": "Install integration…",
+ "Enable and configure your favorite third-party integrations with Outline.": "Enable and configure your favorite third-party integrations with Outline."
```

> See the full diff: https://github.com/outline/outline/pull/9050/files
## Submit the fix
The fix was submitted under this PR: https://github.com/outline/outline/pull/9050




