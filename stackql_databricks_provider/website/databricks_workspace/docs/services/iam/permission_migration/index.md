---
title: permission_migration
hide_title: false
hide_table_of_contents: false
keywords:
  - permission_migration
  - iam
  - databricks_workspace
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the permission_migration resource in the databricks_workspace iam service using SQL"
custom_edit_url: null
image: /img/stackql-databricks_workspace-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes, gets or lists a <code>permission_migration</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="permission_migration" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="databricks_workspace.iam.permission_migration" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

`SELECT` not supported for this resource, use `SHOW METHODS` to view available operations for the resource.


## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#migrate"><CopyableCode code="migrate" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-deployment_name"><code>deployment_name</code></a>, <a href="#parameter-workspace_domain"><code>workspace_domain</code></a>, <a href="#parameter-workspace_id"><code>workspace_id</code></a>, <a href="#parameter-from_workspace_group_name"><code>from_workspace_group_name</code></a>, <a href="#parameter-to_account_group_name"><code>to_account_group_name</code></a></td>
    <td></td>
    <td>Migrate Permissions.</td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-deployment_name">
    <td><CopyableCode code="deployment_name" /></td>
    <td><code>string</code></td>
    <td>The Databricks workspace deployment name: the host prefix of the workspace URL (dbc-abcd0123-a1bc on AWS, adb-1234567890123456.7 on Azure, 1234567890123456.7 on GCP). Set DATABRICKS_DEPLOYMENT_NAME to default it for the session. (default: dbc-abcd0123-a1bc, x-stackQL-envVar: DATABRICKS_DEPLOYMENT_NAME)</td>
</tr>
<tr id="parameter-workspace_domain">
    <td><CopyableCode code="workspace_domain" /></td>
    <td><code>string</code></td>
    <td>The Databricks workspace domain suffix for the cloud. Selected by DATABRICKS_CLOUD (aws, azure or gcp; default aws). (default: cloud.databricks.com, x-stackQL-envVarSelector: &#123;"envVar":"DATABRICKS_CLOUD","default":"aws","values":&#123;"aws":"cloud.databricks.com","azure":"azuredatabricks.net","gcp":"gcp.databricks.com"&#125;&#125;)</td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="migrate"
    values={[
        { label: 'migrate', value: 'migrate' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="migrate">

Migrate Permissions.

```sql
INSERT INTO databricks_workspace.iam.permission_migration (
workspace_id,
from_workspace_group_name,
to_account_group_name,
size,
deployment_name,
workspace_domain
)
SELECT 
{{ workspace_id }} /* required */,
'{{ from_workspace_group_name }}' /* required */,
'{{ to_account_group_name }}' /* required */,
{{ size }},
'{{ deployment_name }}',
'{{ workspace_domain }}'
RETURNING
permissions_migrated
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: permission_migration
  props:
    - name: deployment_name
      value: "{{ deployment_name }}"
      description: Required parameter for the permission_migration resource.
    - name: workspace_domain
      value: "{{ workspace_domain }}"
      description: Required parameter for the permission_migration resource.
    - name: workspace_id
      value: {{ workspace_id }}
      description: |
        WorkspaceId of the associated workspace where the permission migration will occur.
    - name: from_workspace_group_name
      value: "{{ from_workspace_group_name }}"
      description: |
        The name of the workspace group that permissions will be migrated from.
    - name: to_account_group_name
      value: "{{ to_account_group_name }}"
      description: |
        The name of the account group that permissions will be migrated to.
    - name: size
      value: {{ size }}
      description: |
        The maximum number of permissions that will be migrated.
`}</CodeBlock>

</TabItem>
</Tabs>
