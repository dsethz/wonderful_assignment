# Tool Design Document: Pharmacy Assistant Agent
This tool design document outlines three tools for querying medication information in a pharmacy context.
For each tool it provides:
1. Tool Definition: A JSON object defining the tool according to MCP standards.
2. Input Schema: A description of the input parameters.
3. Output Schema: A description of the output structure.
4. Error Taxonomy & Fallbacks: A description of possible error cases and how to handle them.
5. Sample responses: Example JSON responses for typical successful and error cases.

<br>

---

## Table of Contents

- [Tool 1: get_medication_by_name](#tool-1-get_medication_by_name)
  - [Definition](#definition)
  - [Input Schema](#input-schema)
  - [Output Schema](#output-schema)
  - [Error Taxonomy & Fallbacks](#error-taxonomy--fallbacks)
  - [Sample responses](#sample-responses)

- [Tool 2: get_medication_stock](#tool-2-get_medication_stock)
  - [Definition](#definition-1)
  - [Input Schema](#input-schema-1)
  - [Output Schema](#output-schema-1)
  - [Error Taxonomy & Fallbacks](#error-taxonomy--fallbacks-1)
  - [Sample responses](#sample-responses-1)

- [Tool 3: get_medication_substitutes](#tool-3-get_medication_substitutes)
  - [Definition](#definition-2)
  - [Input Schema](#input-schema-2)
  - [Output Schema](#output-schema-2)
  - [Error Taxonomy & Fallbacks](#error-taxonomy--fallbacks-2)
  - [Sample responses](#sample-responses-2)

<br>

---

## Tool 1: get_medication_by_name
<br>

### Definition
```json
{
    "name": "get_medication_by_name",
    "title": "Get Medication By Name",
    "description": "Find factual data about a medication. Returns a list of matches or an empty list if not found.",
    "inputSchema": {
        "type": "object",
        "properties": {
            "name": { 
                "type": "string",
                "description": "The name of the medication (brand or generic or active ingredient)."
            },
            "strength_mg": { 
                "type": "integer",
                "description": "Strength in milligrams to specify the exact formulation."
            }
        },
        "required": ["name"]
    },
    "outputSchema": {
        "type": "object",
        "properties": {
            "status": {
                "type": "string",
                "enum": ["found", "not_found"],
                "description": "The result status of the search. 'found' = success; 'not_found' = no data."
            },
            "matches": {
                "type": "array",
                "description": "List of medications found. Returns an empty array if status is 'not_found'.",
                "items": {
                    "type": "object",
                    "properties": {
                        "name": { 
                            "type": "string",
                            "description": "Medication name."
                        },
                        "active_ingredient": { 
                            "type": "string",
                            "description": "The active ingredient in the medication."
                        },
                        "strength_mg": { 
                            "type": "integer",
                            "description": "Medication strength in milligrams."
                        },
                        "dosage_instructions": {
                            "type": "string",
                            "description": "Recommended dosage instructions for the medication."
                        },
                        "in_stock": {
                            "type": "boolean",
                            "description": "Indicates if the medication is currently in stock."
                        },
                        "requires_prescription": {
                            "type": "boolean",
                            "description": "Indicates if the medication requires a prescription."
                        },
                         "form": {
                            "type": "string",
                            "description": "The form of the medication (e.g., tablet, capsule, liquid)."
                        }
                    },
                    "required": ["name", "in_stock", "requires_prescription"]
                }
            },
            "error_message": {
              "type": "string",
              "description": "Detailed explanation of the failure. Present only if status 'not_found'."
            }
        },
        "required": ["status", "matches"]
    },
    "annotations": {
        "readOnlyHint": "true"
    }
}
```

### Input Schema
The tool accepts a JSON object with the following parameters:

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `name` | `string` | Yes | The search query. Accepts brand names (e.g., "Advil"), generic names, or active ingredients (e.g., "Ibuprofen"). |
| `strength_mg` | `integer` | No | Optional filter. If provided, restricts results to exact dosage strength (e.g., `400`). |


### Output Schema
The tool returns a wrapper object containing the search status and a list of results.

| Field | Type | Description |
| :--- | :--- | :--- |
| `status` | `string` | Returns either of `["found", "not_found"]`. The primary signal for the Agent's logic flow. |
| `matches` | `array` | A list of medication objects. <br>• If `status` is `found`: Contains 1 or more items.<br>• If `status` is `not_found`: Returns `[]` (empty array). |
| `error_message` | `string` | Context for failures. Only present if `status` is `not_found`. |

**Object Schema (Items inside `matches`):**

| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | `string` | Commercial or generic name. |
| `active_ingredient` | `string` | The chemical compound. |
| `strength_mg` | `integer` | Dosage strength. |
| `form` | `string` | Physical form (e.g., Tablet, Gel, Syrup). |
| `dosage_instructions` | `string` | Standard usage text. |
| `in_stock` | `boolean` | Inventory availability. |
| `requires_prescription` | `boolean` | Regulatory status. |


### Error Taxonomy & Fallbacks
Using MCP standards, the output will be wrapped by a results object that contains an `isError` boolean. 
The following table outlines possible error scenarios and the agent's fallback behavior. The Fallback 
Behavior described here emerges by providing general instructions in the system prompt and error messages 
provided by the tool that steer the agent response without being too verbose.

| Scenario | Protocol Signal | Description | Agent Fallback Behavior |
| :--- | :--- | :--- | :--- |
| **No Matches Found** | `status: "not_found"`<br>`isError: false` | The search executed successfully, but no medication matched the name in the database. | **Recovery:** Inform the user the specific name wasn't found. Ask to verify spelling or request the active ingredient instead. |
| **Ambiguous Result** | `status: "found"`<br>`matches: [Item A, Item B]`<br>`isError: false` | **Not an error**, but a critical edge case. The search returned multiple variations (e.g., "Nurofen" returned Tablets, Gel, and Syrup). | **Clarification:** Do not guess. List the available forms or strengths found and explicitly ask the user which one they are referring to. |
| **Database Timeout** | `isError: true`<br>Text: *"Connection timed out"* | The inventory system is unresponsive or slow. | **Graceful Fail:** Apologize for the technical delay. If the user asked for generic info (usage), you may answer from general knowledge with a *strict disclaimer*. |
| **Invalid Input** | `isError: true`<br>Text: *"Invalid argument..."* | The agent provided parameters that violate the schema (e.g., a string "high" for `strength_mg`). | **Self-Correction:** The agent should interpret this as its own mistake, analyze the error message, and retry the tool call with corrected parameters (e.g., removing the invalid field). |

### Sample responses

**Scenario 1: Success (Ambiguous / Multiple Matches)**\
This responses is wrapped in MCP result objects under the `content` field (see Scenario 3 example).

*Input: `name="Acamol"`*
```json
{
    "status": "found",
    "matches": [
        {
            "name": "Acamol Caplets",
            "active_ingredient": "Paracetamol",
            "strength_mg": 500,
            "form": "Caplet",
            "dosage_instructions": "1-2 caplets every 4-6 hours. Max 8 per day.",
            "in_stock": true,
            "requires_prescription": false
        },
        {
            "name": "Acamol Focus",
            "active_ingredient": "Paracetamol, Caffeine",
            "strength_mg": 250,
            "form": "Tablet",
            "dosage_instructions": "2 tablets every 6 hours.",
            "in_stock": true,
            "requires_prescription": false
        }
    ]
}
```

**Scenario 2: Name Not Found**\
This responses is wrapped in MCP result objects under the `content` field (see Scenario 3 example).

*Input: `name="Xanax"`*
```json
{
    "status": "not_found",
    "matches": [],
    "error_message": "No medication found matching 'Xanax' in the formulary."
}
```

**Scenario 3: Tool Execution Error**\
This response occurs when the underlying infrastructure fails; the `isError` flag signals the agent to treat the content as a system failure rather than a logical tool output.

*Input: `name="Xanax"`*
```json
{
    "isError": true,
    "content": [
        {
            "type": "text",
            "text": "Connection to inventory database timed out (504 Gateway Timeout)."
        }
    ]
}
```

<br>

---

## Tool 2: get_medication_stock
<br>

### Definition
```json
{
    "name": "get_medication_stock",
    "title": "Get Medication Stock",
    "description": "Check the precise inventory quantity of a medication at a specific branch or the current location.",
    "inputSchema": {
        "type": "object",
        "properties": {
            "medication_name": { 
                "type": "string",
                "description": "The exact name of the medication to check."
            },
            "branch_id": { 
                "type": "string",
                "description": "Optional branch ID. If omitted, checks the current user's local branch."
            }
        },
        "required": ["medication_name"]
    },
    "outputSchema": {
        "type": "object",
        "properties": {
            "status": {
                "type": "string",
                "enum": ["available", "out_of_stock", "item_unknown"],
                "description": "Inventory status."
            },
            "quantity": {
                "type": "integer",
                "description": "Exact number of units available."
            },
            "shelf_location": {
                "type": "string",
                "description": "Physical location in the store (e.g., 'Aisle 3, Shelf B')."
            },
            "last_updated": {
                "type": "string",
                "description": "Timestamp of the last inventory sync."
            },
            "error_message": {
                "type": "string",
                "description": "Context for failures. Present only if status is 'item_unknown'."
            }
        },
        "required": ["status", "quantity"]
    },
    "annotations": {
        "readOnlyHint": "true"
    }
}
```

### Input Schema
The tool accepts a JSON object with the following parameters:

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `medication_name` | `string` | Yes | The specific medication name. |
| `branch_id` | `string` | No | Identifier for a specific store branch. Defaults to current store if null. |

### Output Schema
The tool returns a JSON object detailing the stock status.

| Field | Type | Description |
| :--- | :--- | :--- |
| `status` | `string` | Returns either of `["available", "out_of_stock", "item_unknown"]`. |
| `quantity` | `integer` | The current stock count. Returns `0` if status is `out_of_stock`. |
| `shelf_location` | `string` | Physical location (e.g., "Behind Counter"). |
| `last_updated` | `string` | ISO 8601 timestamp of data freshness. |
| `error_message` | `string` | Context for failures. Only present if `status` is `item_unknown`. |

### Error Taxonomy & Fallbacks
Using MCP standards, the output will be wrapped by a results object that contains an `isError` boolean. 
The following table outlines possible error scenarios and the agent's fallback behavior. The Fallback 
Behavior described here emerges by providing general instructions in the system prompt and error messages 
provided by the tool that steer the agent response without being too verbose.

| Scenario | Protocol Signal | Description | Agent Fallback Behavior |
| :--- | :--- | :--- | :--- |
| **Item Unknown** | `status: "item_unknown"`<br>`isError: false` | The inventory system does not recognize the name provided. | **Clarification:** Ask the user to confirm the exact name or run a search first. |
| **Out of Stock** | `status: "out_of_stock"`<br>`quantity: 0`<br>`isError: false` | The item exists but quantity is zero. | **Proactive Assistance:** Inform the user it is out of stock and immediately offer to check for **substitutes** or nearby branches. |
| **System Error** | `isError: true` | Connection failure. | **Graceful Fail:** Apologize for the technical delay. State that stock levels cannot be verified right now and to try again later. |

### Sample responses

**Scenario 1: In Stock**\
This responses is wrapped in MCP result objects under the `content` field (see Scenario 3 example).

*Input: `medication_name="Acamol Caplets"`*
```json
{
    "status": "available",
    "quantity": 42,
    "shelf_location": "Aisle 2, Row 4",
    "last_updated": "2023-10-27T10:00:00Z"
}
```

**Scenario 2: Out of Stock**\
This responses is wrapped in MCP result objects under the `content` field (see Scenario 3 example).

*Input: `medication_name="Nurofen Gel"`*
```json
{
    "status": "out_of_stock",
    "quantity": 0,
    "shelf_location": "Aisle 4",
    "last_updated": "2023-10-27T10:05:00Z"
}
```

**Scenario 3: Tool Execution Error**\
This response occurs when the underlying infrastructure fails; the `isError` flag signals the agent to treat the content as a system failure rather than a logical tool output.

*Input: `medication_name="Nurofen Gel"`*
```json
{
  "isError": true,
  "content": [
    {
      "type": "text",
      "text": "Inventory Service Unavailable (503)."
    }
  ]
}
```

<br>

---

## Tool 3: get_medication_substitutes
<br>

### Definition
```json
{
    "name": "get_medication_substitutes",
    "title": "Get Medication Substitutes",
    "description": "Find alternative medications with the same active ingredient and strength.",
    "inputSchema": {
        "type": "object",
        "properties": {
            "medication_name": { 
                "type": "string",
                "description": "The name of the medication to find substitutes for."
            }
        },
        "required": ["medication_name"]
    },
    "outputSchema": {
        "type": "object",
        "properties": {
            "status": {
                "type": "string",
                "enum": ["found", "no_substitutes", "item_unknown"],
                "description": "Search status."
            },
            "substitutes": {
                "type": "array",
                "description": "List of alternative medications.",
                "items": {
                    "type": "object",
                    "properties": {
                        "name": { 
                            "type": "string",
                            "description": "Medication name."
                        },
                        "active_ingredient": { 
                            "type": "string",
                            "description": "The active ingredient in the medication."
                        },
                        "strength_mg": { 
                            "type": "integer",
                            "description": "Medication strength in milligrams."
                        },
                        "dosage_instructions": {
                            "type": "string",
                            "description": "Recommended dosage instructions for the medication."
                        },
                        "in_stock": {
                            "type": "boolean",
                            "description": "Indicates if the medication is currently in stock."
                        },
                        "requires_prescription": {
                            "type": "boolean",
                            "description": "Indicates if the medication requires a prescription."
                        },
                         "form": {
                            "type": "string",
                            "description": "The form of the medication (e.g., tablet, capsule, liquid)."
                        }
                    },
                    "required": ["name", "in_stock", "requires_prescription"]
                }
            },
            "error_message": {
                "type": "string",
                "description": "Context for failures. Present only if status is 'no_substitutes' or 'item_unknown'."
            }
        },
        "required": ["status", "substitutes"]
    },
    "annotations": {
        "readOnlyHint": "true"
    }
}
```

### Input Schema
The tool accepts a JSON object with the following parameters:

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `medication_name` | `string` | Yes | The name of the medication to find substitutes for. |

### Output Schema
The tool returns a wrapper object containing the search status and a list of substitutes.

| Field | Type | Description |
| :--- | :--- | :--- |
| `status` | `string` | Returns either of `["found", "no_substitutes", "item_unknown"]`. |
| `substitutes` | `array` | A list of medication objects. Returns `[]` if status is not `found`. |
| `error_message` | `string` | Context for failures. Only present if `status` is `no_substitutes` or `item_unknown`. |

**Object Schema (Items inside `substitutes`):**

| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | `string` | Commercial or generic name. |
| `active_ingredient` | `string` | The chemical compound. |
| `strength_mg` | `integer` | Dosage strength. |
| `form` | `string` | Physical form (e.g., Tablet, Gel, Syrup). |
| `dosage_instructions` | `string` | Standard usage text. |
| `in_stock` | `boolean` | Inventory availability. |
| `requires_prescription` | `boolean` | Regulatory status. |

### Error Taxonomy & Fallbacks
Using MCP standards, the output will be wrapped by a results object that contains an `isError` boolean. 
The following table outlines possible error scenarios and the agent's fallback behavior. The Fallback Behavior
described here emerges by providing general instructions in the system prompt and error messages provided by 
the tool that steer the agent response without being too verbose.

| Scenario | Protocol Signal | Description | Agent Fallback Behavior |
| :--- | :--- | :--- | :--- |
| **No Substitutes** | `status: "no_substitutes"`<br>`isError: false` | No alternatives exist in the formulary. | **Resolution:** Inform the user no direct substitute exists and suggest consulting a pharmacist or doctor. |
| **Unknown Item** | `status: "item_unknown"`<br>`isError: false` | The source medication name is invalid. | **Correction:** Ask user to verify the medication name. |
| **System Error** | `isError: true` | Database failure. | **Graceful Fail:** Apologize for the technical delay, state that the Database is currently unavailable, and to try again at a later time point. |

### Sample responses

**Scenario 1: Found Substitutes**\
This responses is wrapped in MCP result objects under the `content` field (see Scenario 3 example).

*Input: `medication_name="Nurofen"`*
```json
{
    "status": "found",
    "substitutes": [
        {
            "name": "Advil",
            "active_ingredient": "Ibuprofen",
            "strength_mg": 200,
            "form": "Tablet"
            "dosage_instructions": "1-2 tablets every 4-6 hours. Max 8 per day.",
            "in_stock": true,
            "requires_prescription": false

        },
        {
            "name": "Generic Ibuprofen",
            "active_ingredient": "Ibuprofen",
            "strength_mg": 200,
            "form": "Tablet"
            "dosage_instructions": "1-2 tablets every 4-6 hours. Max 8 per day.",
            "in_stock": true,
            "requires_prescription": false
        }
    ]
}
```

**Scenario 2: No Substitutes**\
This responses is wrapped in MCP result objects under the `content` field (see Scenario 3 example).

*Input: `medication_name="UniqueDrug"`*
```json
{
    "status": "no_substitutes",
    "substitutes": [],
    "error_message": "No substitute found matching 'UniqueDrug' in the formulary."
}
```

**Scenario 3: Tool Execution Error**\
This response occurs when the underlying infrastructure fails; the `isError` flag signals the agent to treat the content as a system failure rather than a logical tool output.

*Input: `medication_name="Nurofen"`*
```json
{
    "isError": true,
    "content": [
        {
            "type": "text",
            "text": "Formulary Database Connection Failed."
        }
    ]
}
```

