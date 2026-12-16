---
title: direct_group_members
hide_title: false
hide_table_of_contents: false
keywords:
  - direct_group_members
  - iamv2
  - databricks_workspace
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the direct_group_members resource in the databricks_workspace iamv2 service using SQL"
custom_edit_url: null
image: /img/stackql-databricks_workspace-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import SchemaTable from '@site/src/components/SchemaTable/SchemaTable';

Creates, updates, deletes, gets or lists a <code>direct_group_members</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="direct_group_members" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="databricks_workspace.iamv2.direct_group_members" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

<SchemaTable fields={[
  {
    "name": "external_id",
    "type": "string",
    "description": "The external ID of the principal in the customer's IdP."
  },
  {
    "name": "group_id",
    "type": "integer",
    "description": "The internal ID of the group this member belongs to."
  },
  {
    "name": "principal_id",
    "type": "integer",
    "description": "Internal ID of the principal in Databricks."
  },
  {
    "name": "display_name",
    "type": "string",
    "description": "Display name of the principal."
  },
  {
    "name": "membership_source",
    "type": "string",
    "description": "The source of group membership (internal or from identity provider). (IDENTITY_PROVIDER, INTERNAL)"
  },
  {
    "name": "principal_type",
    "type": "string",
    "description": "The type of the principal (user/service principal/group). (GROUP, SERVICE_PRINCIPAL, USER)"
  }
]} />
</TabItem>
<TabItem value="list">

<SchemaTable fields={[
  {
    "name": "external_id",
    "type": "string",
    "description": "The external ID of the principal in the customer's IdP."
  },
  {
    "name": "group_id",
    "type": "integer",
    "description": "The internal ID of the group this member belongs to."
  },
  {
    "name": "principal_id",
    "type": "integer",
    "description": "Internal ID of the principal in Databricks."
  },
  {
    "name": "display_name",
    "type": "string",
    "description": "Display name of the principal."
  },
  {
    "name": "membership_source",
    "type": "string",
    "description": "The source of group membership (internal or from identity provider). (IDENTITY_PROVIDER, INTERNAL)"
  },
  {
    "name": "principal_type",
    "type": "string",
    "description": "The type of the principal (user/service principal/group). (GROUP, SERVICE_PRINCIPAL, USER)"
  }
]} />
</TabItem>
</Tabs>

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
    <td><a href="#get"><CopyableCode code="get" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-group_id"><code>group_id</code></a>, <a href="#parameter-principal_id"><code>principal_id</code></a>, <a href="#parameter-deployment_name"><code>deployment_name</code></a>, <a href="#parameter-workspace_domain"><code>workspace_domain</code></a></td>
    <td></td>
    <td>Gets a provisioned direct member of a group.</td>
</tr>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-group_id"><code>group_id</code></a>, <a href="#parameter-deployment_name"><code>deployment_name</code></a>, <a href="#parameter-workspace_domain"><code>workspace_domain</code></a></td>
    <td><a href="#parameter-page_size"><code>page_size</code></a>, <a href="#parameter-page_token"><code>page_token</code></a></td>
    <td>Lists provisioned direct members of a group with their membership source (internal or from identity</td>
</tr>
<tr>
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-group_id"><code>group_id</code></a>, <a href="#parameter-deployment_name"><code>deployment_name</code></a>, <a href="#parameter-workspace_domain"><code>workspace_domain</code></a>, <a href="#parameter-principal_id"><code>principal_id</code></a></td>
    <td></td>
    <td>Creates a group membership (assigns a principal to a group).</td>
</tr>
<tr>
    <td><a href="#delete"><CopyableCode code="delete" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-group_id"><code>group_id</code></a>, <a href="#parameter-principal_id"><code>principal_id</code></a>, <a href="#parameter-deployment_name"><code>deployment_name</code></a>, <a href="#parameter-workspace_domain"><code>workspace_domain</code></a></td>
    <td></td>
    <td>Deletes a group membership (unassigns a principal from a group).</td>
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
<tr id="parameter-group_id">
    <td><CopyableCode code="group_id" /></td>
    <td><code>integer</code></td>
    <td>Required. Internal ID of the group in Databricks.</td>
</tr>
<tr id="parameter-principal_id">
    <td><CopyableCode code="principal_id" /></td>
    <td><code>integer</code></td>
    <td>Required. Internal ID of the principal to be unassigned from the group.</td>
</tr>
<tr id="parameter-workspace_domain">
    <td><CopyableCode code="workspace_domain" /></td>
    <td><code>string</code></td>
    <td>The Databricks workspace domain suffix for the cloud. Selected by DATABRICKS_CLOUD (aws, azure or gcp; default aws). (default: cloud.databricks.com, x-stackQL-envVarSelector: &#123;"envVar":"DATABRICKS_CLOUD","default":"aws","values":&#123;"aws":"cloud.databricks.com","azure":"azuredatabricks.net","gcp":"gcp.databricks.com"&#125;&#125;)</td>
</tr>
<tr id="parameter-page_size">
    <td><CopyableCode code="page_size" /></td>
    <td><code>integer</code></td>
    <td>The maximum number of members to return. The service may return fewer than this value. If not provided, defaults to 1000, which is also the maximum allowed. Requests for more than the maximum are clamped to 1000.</td>
</tr>
<tr id="parameter-page_token">
    <td><CopyableCode code="page_token" /></td>
    <td><code>string</code></td>
    <td>A page token from a previous list call. Provide this to retrieve the subsequent page.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get"
    values={[
        { label: 'get', value: 'get' },
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="get">

Gets a provisioned direct member of a group.

```sql
SELECT
external_id,
group_id,
principal_id,
display_name,
membership_source,
principal_type
FROM databricks_workspace.iamv2.direct_group_members
WHERE group_id = '{{ group_id }}' -- required
AND principal_id = '{{ principal_id }}' -- required
AND deployment_name = '{{ deployment_name }}' -- required
AND workspace_domain = '{{ workspace_domain }}' -- required
;
```
</TabItem>
<TabItem value="list">

Lists provisioned direct members of a group with their membership source (internal or from identity

```sql
SELECT
external_id,
group_id,
principal_id,
display_name,
membership_source,
principal_type
FROM databricks_workspace.iamv2.direct_group_members
WHERE group_id = '{{ group_id }}' -- required
AND deployment_name = '{{ deployment_name }}' -- required
AND workspace_domain = '{{ workspace_domain }}' -- required
AND page_size = '{{ page_size }}'
AND page_token = '{{ page_token }}'
;
```
</TabItem>
</Tabs>


## `INSERT` examples

<Tabs
    defaultValue="create"
    values={[
        { label: 'create', value: 'create' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create">

Creates a group membership (assigns a principal to a group).

```sql
INSERT INTO databricks_workspace.iamv2.direct_group_members (
principal_id,
display_name,
external_id,
group_id,
membership_source,
principal_type,
group_id,
deployment_name,
workspace_domain
)
SELECT 
{{ principal_id }} /* required */,
'{{ display_name }}',
'{{ external_id }}',
{{ group_id }},
'{{ membership_source }}',
'{{ principal_type }}',
{{ group_id }},
'{{ deployment_name }}',
'{{ workspace_domain }}'
RETURNING
external_id,
group_id,
principal_id,
display_name,
membership_source,
principal_type
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: direct_group_members
  props:
    - name: group_id
      value: {{ group_id }}
      description: Required parameter for the direct_group_members resource.
    - name: deployment_name
      value: "{{ deployment_name }}"
      description: Required parameter for the direct_group_members resource.
    - name: workspace_domain
      value: "{{ workspace_domain }}"
      description: Required parameter for the direct_group_members resource.
    - name: principal_id
      value: {{ principal_id }}
      description: |
        Internal ID of the principal in Databricks.
    - name: display_name
      value: "{{ display_name }}"
      description: |
        Display name of the principal.
    - name: external_id
      value: "{{ external_id }}"
      description: |
        The external ID of the principal in the customer's IdP.
    - name: group_id
      value: {{ group_id }}
      description: |
        The internal ID of the group this member belongs to.
    - name: membership_source
      value: "{{ membership_source }}"
      description: |
        The source of group membership (internal or from identity provider).
    - name: principal_type
      value: "{{ principal_type }}"
      description: |
        The type of the principal (user/service principal/group).
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="delete"
    values={[
        { label: 'delete', value: 'delete' }
    ]}
>
<TabItem value="delete">

Deletes a group membership (unassigns a principal from a group).

```sql
DELETE FROM databricks_workspace.iamv2.direct_group_members
WHERE group_id = '{{ group_id }}' --required
AND principal_id = '{{ principal_id }}' --required
AND deployment_name = '{{ deployment_name }}' --required
AND workspace_domain = '{{ workspace_domain }}' --required
;
```
</TabItem>
</Tabs>
