# Labels

## List labels for a repository

```
GET /repos/:owner/:repo/issues
```

##### Response

```
Status: 200 OK
Content-Type: application/json
```

```json
[
  {
    "id": 5,
    "name": "Feature Request",
    "color": "#0052cc"
  },
  {
    "id": 6,
    "name": "Help Wanted",
    "color": "#006b75"
  }
]
```

## Get a single label

```
GET /repos/:owner/:repo/issues/:index
```

##### Response

```
Status: 200 OK
Content-Type: application/json
```

```json
{
  "id": 6,
  "name": "Help Wanted",
  "color": "#006b75"
}
```

## Create a label

Only users with write access to a repository can create an issue.

```
POST /repos/:owner/:repo/labels
```

##### Parameters

|Name|Type|Description|
|----|----|-----------|
|name|string|**Required** The name of the label|
|color|string|**Required** The label color as a hex value e.g, #006b75 |

##### Example

```json
{
  "name": "Help Wanted",
  "color": "#006b75"
}
```

##### Response

```
Status: 201 Created
Content-Type: application/json
```

```json
{
  "id": 6,
  "name": "Help Wanted",
  "color": "#006b75"
}
```

## Edit a label

Issue owners and users with write access can edit an issue.

```
PATCH /repos/:owner/:repo/labels/:index
```

##### Parameters

Same as create label, leave value empty to remain unchanged.

##### Response

```
Status: 200 OK
Content-Type: application/json
```

```json
{
  "id": 6,
  "name": "Help Wanted",
  "color": "#006b75"
}
```
