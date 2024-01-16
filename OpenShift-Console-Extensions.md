Console Extensions are plugins that allow you to inject additional functionality into existing applications. 

# Instructions

## Setting Up the ‘Provider’

This ‘provider’ creates the functionality that will be consumed. 

<b>1. Create a `console-extensions.json` file that declares all the available extensions/plugins in your provider.</b> <br>
You must name this file `console-extensions.json` … there is probably some operator that collects these files in a store. You can use this function to access the  store of extensions: `useResolvedExtentsion(isFooTypeExtension)`. https://github.com/openshift/console/blob/8bde63cc9377ea70c55eae14d60313ef6ff191b2/frontend/packages/console-dynamic-plugin-sdk/src/api/useResolvedExtensions.ts#L8
- Example Code
        
        ```jsx
        // [logging-view-plugin/web/console-extensions.json](https://github.com/openshift/logging-view-plugin/blob/main/web/console-extensions.json)
        [
        	{
            "type": "console.action/provider", // types are defined in SDK https://github.com/openshift/console/blob/master/frontend/packages/console-dynamic-plugin-sdk/docs/console-extensions.md#consoleactionprovider
            "properties": {
              "contextId": "alert-detail-toolbar-actions", // This Id allows you to filter for a specific extension
              "provider": { "$codeRef": "LogActionsProvider" } // This points a key:value in package.json which will tell you the file the extension will come from
          },
        ]
        ```
        

<b>2. In `package.json` define a `consolePlugin` . </b>
- Example Code
    
    ```jsx
    // [logging-view-plugin/web/package.json](https://github.com/openshift/logging-view-plugin/blob/main/web/package.json)
    {
    	name:...
    	version:...
    	scripts:...
    	devDepenencies:...
    	overrides:...
    	"consolePlugin": {
        "name": "logging-view-plugin",
        "version": "0.0.1",
        "displayName": "Logging View Plugin",
        "description": "This plugin adds the logs UI to Openshift console",
        "exposedModules": {
          "LogsPage": "./pages/logs-page",
          "LogsDetailPage": "./pages/logs-detail-page",
          **"LogActionsProvider": "./hooks/useLogActionsExtension",**
          "LogsDevPage": "./pages/logs-dev-page",
          "getUserAlertingRules": "./getUserAlertingRules",
          "getPlatformAlertingRules": "./getPlatformAlertingRules",
          "LogsAlertMetrics": "./components/alerts/logs-alerts-metrics"
        },
        "dependencies": {
          "@console/pluginAPI": "*"
        }
      },
    	dependencies:...
    }
    ```
    
<b>3. Define your extensions in the module you exposed (e.g., `useLogsActionsExtension`)</b>
- Example Code
    
    ```tsx
    // [logging-view-plugin/web/src/hooks/useLogActionsExtension.tsx](https://github.com/openshift/logging-view-plugin/blob/main/web/src/hooks/useLogActionsExtension.tsx)
    import { Action, Alert, ExtensionHook } from '@openshift-console/dynamic-plugin-sdk';
    import { ListIcon } from '@patternfly/react-icons';
    import React from 'react';
    import { useTranslation } from 'react-i18next';
    
    type LogActionsExtensionOptions = {
      alert?: Alert;
    };
    
    const useLogActionsExtension: ExtensionHook<Array<Action>, LogActionsExtensionOptions> = (
      options,
    ) => {
      const { t } = useTranslation('plugin__logging-view-plugin');
    
      // TODO: transform promQL into logQL
      const alertQuery = options.alert?.rule?.query ?? '';
      const href = `/monitoring/logs?q=${alertQuery}`;
      const [actions] = React.useState([
        {
          id: 'link-to-logs',
          label: (
            <>
              <ListIcon /> {t('See related logs')}
            </>
          ),
          cta: { href },
        },
      ]);
    
      return [actions, true, null];
    };
    
    export default useLogActionsExtension;
    ```
    

## Setting Up the ‘Consumer’

The ‘consumer’ is the application that will receive the plugin. 

# Resources

1. OpenShift Console Dynamic Plugin SDK — console extensions  

https://github.com/openshift/console/blob/master/frontend/packages/console-dynamic-plugin-sdk/docs/console-extensions.md#consoleactionprovider

1. OpenShift Dynamic Plugin Demo 

https://github.com/openshift/console/tree/8bde63cc9377ea70c55eae14d60313ef6ff191b2/dynamic-demo-plugin