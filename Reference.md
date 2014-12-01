## Contents
* [Config](#config)
* [Inventory](#inventory)
* [Events](#events)

---

### Config

Config is a required initialization object that needs to be passed to `AdManager.init()`.

| Property Name        | Type    |
| -------------------- | ------- |
| `account`            | integer |
| `inventory`          | array   |
| `insertion_selector` | string  |
| `type`*              | string  |

__* Optional__

---

#### account

**Type:** Integer

**Default:** `none; must be specified`

**Description:** Your network code. You can find your network code in the "Admin" tab of DFP.

---

#### inventory

**Type:** Array

**Default:** `none; must be specified`

**Description:** An array of one or more objects that define different ad types. See the Inventory section below.

Ex.,
```javascript
{
   slot: 'Unit_Name_in_DFP',
   id: 'data_attribute_id',
   iteration: 0,
   sizes: [
       [728, 90],
       [970, 250],
       [1000, 220] 
   ],
   type: 'desktop'
}
```
---

#### type

**Type:** String

**Default:** `"desktop"`

**Description:** This determines if the ad will appear on desktop or mobile devices. By default, ads will appear on desktop devices only. The device type is natively detected by AdManager using...

Possible values:
* `"desktop"`
* `"mobile"`

***

### Inventory

The inventory array is a collection of objects that represent different ad positions.

| Property Name        | Type    |
| -------------------- | ------- |
| `slot`               | String  |
| `id`                 | String  |
| `iteration`*         | Integer |
| `sizes`              | Array   |
| `dynamic`            | Boolean |
| `insertion_enabled`  | Boolean |
| `insertion_selector` | String  |

__* Optional__

---

#### insertion_enabled

**Type:** Boolean

**Default:** `false`

**Description:** This enables/disables dynamic insertion. If set to `false`, AdManager will expect a `<div>` container on the page with an `id` attribute that corresponds to the id declared in the Inventory object.

---

#### insertion_selector

**Type:** String

**Default:** `none; optional`

**Description:** This is needed only for dynamic insertion. The string is a jQuery selector that specifies an nth-child insertion point for the new ad.

Ex.,

```javascript
insertion_selector: '.sidebar p'
```

---

### Events

| Event                | Arguments            |
| -------------------- | -------------------- |
| `GPT:initPageAds`    |                      |
| `GPT:libraryLoaded`  |                      |
| `GPT:adUnitRendered` | `name, size`         |
| `GPT:slotsDefined`   |                      |
| `GPT:scroll`         |                      |
| `GPT:resize`         |                      |
| `GPT:updateUI`       |                      |