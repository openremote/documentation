# OpenRemote as Edge Gateway

## Overview
An Edge Gateway is an OpenRemote Manager that connects to another OpenRemote Manager (referred to as central manager here on); and is intended for scenarios where a Manager is required within a LAN without being exposed directly to the internet and is quite often running on constrained hardware.

The edge gateway establishes the connection to the central manager using the WebSocket API and the Edge Gateway must be provisioned in the central Manager to generate OAuth client credentials which can then be used by the edge gateway to authenticate.

An edge gateway connection is defined per edge gateway realm and only a single connection can be made to a central manager per realm.

## Interaction via the Gateway asset
The edge gateway is the master and the central manager is a slave; when an edge gateway is not connected to the central manager then any attempt to interact with the edge gateway assets on the central manager will result in an error, when an edge gateway connects to a central manager the edge gateway assets are synchronized (uni-directional synchronization from edge gateway to central manager), any change to an edge gateway asset is then also sent to the central manager to maintain synchronization. When interacting with an edge gateway asset via the central manager the request is forwarded to the edge gateway and the edge gateway handles the request and any resulting asset changes are then also forwarded to the central manager.

Depending on network connection there can be a delay between interacting with an edge gateway asset via the central manager and the interaction being completed and relayed back to the central manager.

**The central manager must be using the Keycloak identity provider**

## Edge gateway setup

### 1. Provisioning in the central manager
Just create a new Asset of type Gateway and the manager will provision a Keycloak client for it with Client Credentials grant type, the client ID and client Secret will then be stored in the clientId and clientSecret attributes of the gateway asset.

![](img/manager-gateway-asset.png)

### 2. Entering credentials in the edge gateway (Connection details)
   1. On the edge gateway login to the manager UI and select the realm you wish to connect to the central manager (only applicable to superusers).
   1. Go to the Manager interconnect page (top right menu)
      1. Enter the host (e.g. `demo.openremote.io`)
      1. Enter port if not using default `80` or `443`
      1. Enter the realm of the gateway asset on the central manager (e.g. `master`)
      1. Enter Client Id and Client Secret which can be found by looking at the attributes of the gateway asset in the central manager
      1. Select secured (if the central manager is using `HTTPS`)
      1. Click Save
      1. In the top right of the dialog the status should change to `CONNECTED`

### 3. Limit data rate at which edge gateway synchronizes (Data sharing)
   1. Select the asset type and attributes which you want to synchronize with the central instance
   1. Select whether you want to limit the data rate and set the time interval

![image](img/manager-interconnect-rate.png)

You can set advanced per-attribute synchronization using the JSON editor. See [GatewayAttributeFilter](https://github.com/openremote/core/blob/a321ea3e972d2e88e79225cf2459a5a026878e54/model/src/main/java/org/openremote/model/gateway/GatewayAttributeFilter.java)
```
[
  {
    "matcher": {
      "recursive": false,
      "realm": {
        "name": "master"
      },
      "types": [
        "ThingAsset"
      ],
      "attributes": {
        "operator": "OR",
        "items": [
          {
            "name": {
              "predicateType": "string",
              "match": "EXACT",
              "caseSensitive": true,
              "value": "attribute1",
              "negate": false
            },
            "negated": false
          },
          {
            "name": {
              "predicateType": "string",
              "match": "EXACT",
              "caseSensitive": true,
              "value": "attribute2",
              "negate": false
            },
            "negated": false
          }
        ]
      },
      "limit": 0
    },
    "duration": "PT1M",
    "durationParsedMillis": 60000
  },
    {
    "matcher": {
      "recursive": false,
      "realm": {
        "name": "master"
      },
      "types": [
        "ThingAsset"
      ],
      "attributes": {
        "operator": "OR",
        "items": [
          {
            "name": {
              "predicateType": "string",
              "match": "EXACT",
              "caseSensitive": true,
              "value": "attribute3",
              "negate": false
            },
            "negated": false
          },
        ]
      },
      "limit": 0
    },
    "duration": "PT10M",
    "durationParsedMillis": 600000
  },
  {
    "matcher": {
      "recursive": false,
      "realm": {
        "name": "master"
      },
      "types": [
        "ThingAsset"
      ],
      "attributes": {
        "items": [
          {
            "name": {
              "predicateType": "string",
              "match": "EXACT",
              "caseSensitive": true,
              "value": "attribute4",
              "negate": false
            },
            "negated": false
          }
        ]
      },
      "limit": 0
    },
    "valueChange": true,
    "durationParsedMillis": null
  },
  {
    "skipAlways": true
  }
]
```

### 4. Add/remove attributes and/or configuration items during synchronization (Asset synchronization)
   1. Allows customization of the attributes and/or configuration items that are sent to the central instance on a per asset & attribute basis (wildcards can also be used)
   1. Until we have a UI to do this configuration you will need to write/copy/paste JSON into the textarea using the following schema:
```
   {
   "*": { <-- Applies to all assets
      "excludeAttributes": ["notes"],
      "excludeAttributeMeta": {
          "*": ["accessPublicRead"],
          "location": [] <-- Don't exclude any meta items for location attribute
      },
      "addAttributeMeta": {
          "*": { <-- MetaMap
             "accessRestrictedRead": true
          },
      }
   },
   "CityAsset": {
      "excludeAttributes": ["city"]
   }
}
```
   3. If a definition exists for a specific asset type or attribute then that should be used instead of any * wildcard definition
   4. If a definition exists for a specific attribute within `excludeMetaItems` then that should be used instead of any * wildcard definition

![image](img/manager-asset-synchronization.png)

## Gateway asset IDs

The central manager does not store synchronized assets under their edge gateway asset IDs.
It maps each edge gateway asset ID to a central asset ID based on the ID of the Gateway asset, using one of two mappings:

- **V2** uses the full Gateway asset ID, so gateways that report the same edge asset ID get different central asset IDs.
  Gateway assets created after the central manager first started on 1.36.0 or later use V2.
- **V1** uses only the first two characters of the Gateway asset ID.
  Two gateways that report the same edge asset ID, such as edge gateways cloned from the same installation, can then map it to the same central asset ID.
  Gateway assets created before that first start keep V1, along with their central asset IDs and history, so upgrading does not require you to register gateways again.

### Resolving asset ID collisions

The central manager rejects a write from a gateway to an asset that belongs to another gateway.
When two V1 gateways collide, the gateway whose write is rejected fails to synchronize, disconnects, and fails again each time it reconnects.
The central manager logs a warning for that gateway that includes `Legacy gateway asset IDs can collide`.

To move the affected gateway to V2:

1. Back up the central history of its assets that you need to keep.
1. Delete its Gateway asset on the central manager.
   This also deletes its synchronized assets and their history.
1. Create a new Gateway asset, as described in [Provisioning in the central manager](#1-provisioning-in-the-central-manager).
1. On the edge gateway, enter the client ID and secret of the new Gateway asset, as described in [Entering credentials in the edge gateway](#2-entering-credentials-in-the-edge-gateway-connection-details).

The edge gateway synchronizes again, and the central manager creates its assets with V2 asset IDs.
Their history from before the new registration does not carry over.
Update anything on the central manager that refers to the old asset IDs, such as rules and dashboards.
The other gateway keeps its asset IDs and history.

:::warning Rolling back below 1.36.0

Back up the central database before you roll back the central manager to a release earlier than 1.36.0.
Older releases use V1 for every gateway, so they can replace the synchronized assets of V2 gateways, along with their central history.
When you upgrade again, Gateway assets created while the older release was running use V2, so their synchronized assets are replaced in the same way.

:::

## Interaction with Gateway Manager UI via Gateway tunnels

On top of the Interaction via the Gateway, you can remotely access the full Manager UI of the Gateway instances of OpenRemote, by creating Gateway tunnels. Note that you first have to [technically configure the (edge) gateway and central instance of OpenRemote to enable the tunnelling set-up](../../developer-guide/070-gateway-tunnelling-setup.md). Next you can access the Manager UI of the Gateway instance via the 'Gateway Tunnels' (Settings) or via a 'Gateway Widget' on the Insights dashboards.

![](img/create-gateway-tunnel.png)
_Creating a gateway tunnel and opening the manager UI of the remote instance which is connected as a gateway._

### Who can open and view tunnels

A tunnel reaches a host and port on the network the gateway sits on, so tunnel access has its own roles rather than following the general admin roles:

| Role | Grants |
| --- | --- |
| `read:tunnels` | See which tunnels are open |
| `write:tunnels` | Open and close tunnels |

Both are part of the `read` and `write` composite roles, but neither is given to new users by default. Assign them explicitly to anyone who needs the 'Gateway Tunnels' settings page, a 'Gateway Widget' on a dashboard, or who opens tunnels through the REST API. Users who were given individual roles rather than a composite will not have them.

A restricted user only sees and controls tunnels for the gateway assets linked to them, on top of the roles above.

The gateway's own service user does not need either role. An edge gateway is told about its open tunnels over its connection to the central instance, not through the API.

## Requirements
### Central Manager
- Must be running the Keycloak identity provider

### Edge Gateway
- Processor: AMD64 or ARM64
- RAM: 4GB (if using Keycloak identity provider) 2GB (if using basic identity provider)
- Disk: 1.5GB (preferably SATA or eMMC)
