---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://platform.kimi.ai/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://platform.kimi.ai/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Update project spend limit

> Update project consume limits in milli-cent. Each field has three semantics: omitted keeps the current value; `null` clears the limit (unlimited); a number sets a new limit.

> [!NOTE]
>
> This endpoint requires an Admin Key with the `org:write` scope, and the key owner must still be an organization admin at call time (otherwise `403 owner_not_admin`).
>
> Sending no fields (empty body `{}`) returns `400 invalid_request`; provide at least one field.

## Tri-state fields and period rules

* Omitted field: keeps the current value for that budget; `null`: clears that budget (back to unlimited); a number: sets that budget.
* Daily, monthly, and total budgets are configured independently. Reaching any configured budget greater than 0 suspends subsequent API requests for the project, regardless of whether the other budgets have been reached. The response returns the complete budget configuration.
* Budget semantics match "Get project spend limit": daily resets at Asia/Shanghai day boundaries, monthly at month boundaries, and the total cumulative budget never resets. When spending reaches a configured daily, monthly, or total budget greater than 0, subsequent API requests for that project are rejected. Consumption statistics and limit enforcement may be delayed, and charges incurred during the delay must still be paid.


## OpenAPI

````yaml PATCH /v1/admin/organizations/projects/{pid}/spend_limits
openapi: 3.0.3
info:
  title: Kimi Admin API
  version: 2026-10-20-beta
  description: >-
    ## Overview


    The Kimi Admin API lets organization administrators manage members,
    invitations, and projects; look up, rename, and revoke inference API keys;
    and query billing, usage, and audit logs — without signing in to the
    console. It is a control-plane API: Admin API credentials cannot call any
    inference endpoint, and inference API keys cannot call this API.


    The base URL is `https://api.moonshot.ai/v1`.


    <Note>

    The Admin API is in **beta** and opens to organizations that have completed
    organization verification. After completing organization verification under
    **Console → Organization → Organization Verification**, organization admins
    can create Admin API keys under **Organization → Admin API Keys**.

    </Note>


    ## Authentication


    Send the Admin API secret (`sk-admin-*`) as a Bearer token:


    ```sh

    curl https://api.moonshot.ai/v1/admin/organizations \
      --header "Authorization: Bearer $MOONSHOT_ADMIN_KEY"
    ```


    A key is bound to exactly one organization; the organization is always
    derived from the key — cross-organization access is impossible by
    construction. If the key owner leaves the organization or is deactivated,
    the key stops working within 30 seconds. Secrets are shown only once, at
    creation or rotation; store them safely.


    ## Scopes


    Every key carries scopes chosen at creation:


    | Scope | Type | Covers |

    | --- | --- | --- |

    | `billing:read` | read | Daily/product bills, request details, interrupted
    requests, account balance, usage aggregation |

    | `org:read` | read | Members, invitations, projects, project members,
    inference API key metadata, spend limits, organization rate limits |

    | `org:write` | write | Write operations on members, invitations, projects,
    and project members; inference API key rename and revoke; and project spend
    limits (implies `org:read`, but not `billing:read` or `audit:read`) |

    | `audit:read` | read | Audit log events |

    | `all` | read+write | Everything above; new scopes are covered
    automatically |


    Write endpoints additionally require the key owner to be an organization
    admin at call time and are rate-limited more strictly (see below).


    ## Rate limits


    | Class | Limit |

    | --- | --- |

    | Read endpoints | 60 requests/minute per organization |

    | Write endpoints | 20 requests/minute per organization |

    | Request details, interrupted requests, usage aggregation | 5 concurrent
    requests per organization |


    Rate limits are counted per organization and endpoint: all Admin Keys in the
    same organization share the quota — more keys do not raise it. Exceeding a
    limit returns `429 rate_limit_exceeded` / `concurrency_limit_exceeded`.


    ## Pagination


    Paginated endpoints (daily/product bills, request details, interrupted
    requests, usage aggregation, audit logs) use cursor pagination: responses
    carry `has_more` and `next`; pass `next` back as the `cursor` query
    parameter. Page size by endpoint: daily/product bills and usage default 100,
    max 1000; request details and interrupted requests default 100, max 10000;
    audit logs default 20, max 100. The cursor carries only the page position —
    restate all filters on every page.


    Organization collection endpoints (members, invitations, projects, project
    members, API keys) return the full list in one response, with no pagination
    parameters. Query parameters outside the protocol (such as `page_size`) are
    silently ignored — double-check parameter names.


    ## Errors


    Errors follow a unified envelope:


    ```json

    {
      "error": {
        "type": "invalid_request_error",
        "code": "invalid_date_range",
        "message": "end must be greater than start.",
        "param": "end",
        "request_id": "..."
      }
    }

    ```


    `data_not_ready` gates the bill endpoints' readiness: current-day data
    becomes ready on T-1 and is queryable from 07:00 CST the next day.


    ## Data conventions


    - Monetary amounts are in **milli-cent** (1 USD = 100,000 milli-cent).

    - Timestamps in query parameters are epoch **milliseconds**; timestamps in
    response bodies are RFC 3339 unless stated otherwise.

    - Time windows are left-closed, right-open, aligned to CST day boundaries;
    timestamps in query parameters are epoch milliseconds, and RFC 3339 in
    responses unless stated otherwise. Passing seconds returns empty data rather
    than an error — check your units.

    - Billing data becomes ready on T-1: the current day is queryable from 07:00
    CST the next day and returns `400 data_not_ready` earlier; interrupted
    request details are exempt (near real time).

    - Retention and window caps: daily/product bills 365 days; request details
    and interrupted requests 90 days with a 31-day per-call cap; audit logs 31
    days per call; usage aggregation windows by granularity (`1m` ≤24 hours,
    `1h` ≤31 days, `1d` ≤93 days, cut on Asia/Shanghai natural days).

    - Each organization holds at most 10 active Admin API keys.
servers:
  - url: https://api.moonshot.ai
    description: Production
security:
  - AdminBearerAuth: []
paths:
  /v1/admin/organizations/projects/{pid}/spend_limits:
    patch:
      tags:
        - Organization
      summary: Update project spend limit
      description: >-
        Update project consume limits in milli-cent. Each field has three
        semantics: omitted keeps the current value; `null` clears the limit
        (unlimited); a number sets a new limit.
      operationId: updateOrgProjectSpendLimit
      parameters:
        - name: pid
          in: path
          required: true
          schema:
            type: string
          description: Project ID.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/OrgSpendLimitUpdateRequest'
      responses:
        '200':
          description: Updated spend limit.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrgSpendLimit'
        '400':
          description: Invalid request parameters (illegal/missing fields).
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrgWriteErrorResponse'
        '401':
          description: >-
            Authentication failed (the Admin API key is invalid,
            deleted/expired, or its owner is no longer active).
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrgWriteErrorResponse'
        '403':
          description: >-
            Insufficient permission (missing the org:write scope, or the key
            owner is not an organization admin).
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrgWriteErrorResponse'
        '404':
          description: Project not found (invalid pid or not in this organization).
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrgWriteErrorResponse'
        '429':
          description: >-
            Rate limit exceeded (requests-per-minute cap or concurrency cap
            hit).
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrgWriteErrorResponse'
        '500':
          description: Internal server error (contact support with the request_id).
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrgWriteErrorResponse'
      security:
        - AdminBearerAuth: []
components:
  schemas:
    OrgSpendLimitUpdateRequest:
      type: object
      additionalProperties: false
      properties:
        daily_consume_limit:
          type: integer
          format: uint64
          minimum: 0
          nullable: true
          description: >-
            Daily spend limit (milli-cent). Omit to keep the current value,
            `null` to clear the limit (unlimited), or a number to set it.
        monthly_consume_limit:
          type: integer
          format: uint64
          minimum: 0
          nullable: true
          description: >-
            Monthly spend limit (milli-cent). Omit to keep the current value,
            `null` to clear the limit (unlimited), or a number to set it.
        total_consume_limit:
          type: integer
          format: uint64
          minimum: 0
          maximum: 9223372036854776000
          nullable: true
          description: >-
            Total cumulative consume limit (milli-cent). Omit to keep the
            current value, `null` to clear the limit (unlimited), or a number to
            set it. Accumulates from project creation and never resets.
      description: At least one field must be present.
    OrgSpendLimit:
      type: object
      required:
        - daily_consume_limit
        - monthly_consume_limit
        - total_consume_limit
      additionalProperties: false
      properties:
        daily_consume_limit:
          type: integer
          format: uint64
          minimum: 0
          nullable: true
          description: >-
            Daily consume limit (milli-cent). Accumulates and resets at
            Asia/Shanghai day boundaries; when spending reaches a configured
            budget greater than 0, subsequent API requests for the project are
            rejected. Consumption statistics and limit enforcement may be
            delayed, and charges incurred during the delay must still be paid.
            Null means not configured (unlimited); 0 means unlimited.
        monthly_consume_limit:
          type: integer
          format: uint64
          minimum: 0
          nullable: true
          description: >-
            Monthly consume limit (milli-cent). Accumulates and resets at
            Asia/Shanghai month boundaries; when spending reaches a configured
            budget greater than 0, subsequent API requests for the project are
            rejected. Consumption statistics and limit enforcement may be
            delayed, and charges incurred during the delay must still be paid.
            Null means not configured (unlimited); 0 means unlimited.
        total_consume_limit:
          type: integer
          format: uint64
          minimum: 0
          nullable: true
          description: >-
            Total cumulative consume limit (milli-cent). Accumulates from
            project creation and never resets; when spending reaches a
            configured limit greater than 0, subsequent API requests for the
            project are rejected. Consumption statistics and limit enforcement
            may be delayed, and charges incurred during the delay must still be
            paid. Null means not configured (unlimited); 0 means unlimited.
    OrgWriteErrorResponse:
      type: object
      required:
        - error
      additionalProperties: false
      properties:
        error:
          $ref: '#/components/schemas/OrgWriteErrorBody'
    OrgWriteErrorBody:
      type: object
      required:
        - type
        - code
        - message
        - request_id
      additionalProperties: false
      properties:
        type:
          type: string
          example: invalid_request_error
        code:
          type: string
          description: Organization write-domain error codes (subset).
          enum:
            - invalid_request
            - invalid_cursor
            - invalid_api_key
            - api_key_inactive
            - insufficient_scope
            - resource_not_found
            - model_limit_already_exists
            - model_limit_not_found
            - member_not_found
            - project_not_found
            - key_not_found
            - invitation_not_found
            - last_admin_protected
            - owner_not_admin
            - rate_limit_exceeded
            - concurrency_limit_exceeded
            - internal_server_error
        message:
          type: string
        param:
          type: string
          nullable: true
        request_id:
          type: string
  securitySchemes:
    AdminBearerAuth:
      type: http
      scheme: bearer
      bearerFormat: Admin API Secret (sk-admin-*)
      description: >-
        Send the Admin API secret as a Bearer token in the Authorization header
        (`Bearer sk-admin-***`). Create Admin Keys under Console → Organization
        → Admin API Keys.

````
