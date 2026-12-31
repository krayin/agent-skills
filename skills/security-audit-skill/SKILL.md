---
name: security-audit-skill
description: Use when assessing a Krayin CRM security report or reviewing a module or diff for ACL and record scope, unsafe imports or exports, file delivery, stored content rendering, mail or account security.
---

# Krayin security audit

Review the requested module, diff or user action in the local source. Start the report with the scope and the access rule under review. For a diff, include the unchanged middleware, query scopes and callers on which the change relies. In a review request, deliver findings. When a fix is requested, fix the shared enforcement point and follow the project's Pest conventions.

## Triage reports and ticket exports

Keep the supplied ticket ID and split independent claims within a ticket. Record the reported revision and whether the reporter tested it or inferred it from source. A subject-only CSV may identify a feature without establishing the expected behavior. Mark those claims as needing details. Link duplicates by entry point, missing control and effect; retain additional input paths or evidence. For a batch, account for each ticket ID in the final result. Apply the sections relevant to each claim.

## Establish the access rule

For role or record-scope claims, read the [krayin-authorization skill](../krayin-authorization/SKILL.md) for branch-specific ACL and scope semantics. Confirm current behavior against the checked-out source. Record the actor's role, action permission, view scope, record owner or group, and intended read or write. Identify the policy evidence in a requirement, permission definition or existing test. If ownership of a shared contact or attachment has ambiguous semantics, flag the policy question.

## Trace the feature

1. Follow the named route through middleware, controller and repository or DataGrid query to the returned fields or persisted changes. Record where the server enforces action permission and where it enforces record scope.
2. Compare other paths for the same data. Select the applicable list, detail, search, autocomplete, export, dashboard aggregate, linked record or download. A count, label or filename can disclose information even when a detail response omits the record.
3. For a change of owner, role or group, check the actor's authority over both the current object and the proposed assignment. For bulk writes, determine which records may change and whether partial success is intended. For imports, follow the validated fields through persistence.
4. Follow request-controlled values into query filters, sort fields, Blade or Vue rendering, and serialized responses as applicable. Check query bindings, allowed identifiers, output escaping and field selection. Inspect uploads for storage visibility and downloads for recipient authorization. For session or queue flows, identify whose authority applies at execution and retrieval, especially after a role or ownership change.
5. Re-read each candidate finding from its entry point, including inherited middleware, repository scopes, relationships and resource transformers. Record any control that resolves the concern. Use local fixture-based regression tests when checking an intended access boundary.

For the module under review, enumerate registered privileged routes, including bulk actions and sensitive downloads. Compare each HTTP method and route name with the effective ACL map and confirm the permission matches the action (for example, bulk deletion requires delete permission). For an unmapped route, verify default denial or the policy behind an explicit allowlist entry. For an unnamed route, trace the actual middleware and controller guards and verify that the required permission is enforced independently of route-name lookup.

For a privileged action, exercise the normal route with a valid session, valid input and, where required, a valid CSRF token. Use an in-scope fixture and a role lacking the action permission. Confirm that the ACL denies the request, the response reveals no protected data, and the target account or settings retain their original values. Grant only the missing permission and repeat the same request to verify the permitted behavior.

## Role checks on related read routes

For a board, search, lookup or timeline, identify the intended read permission for that endpoint. Inspect its exact ACL mapping and the middleware decision for unmapped routes, including any allowlist or prefix fallback. A route under a feature prefix may belong to another action, such as composing an email from a lead.

Keep the fixture record inside the user's data scope throughout the test. Give a custom role only an adjacent action such as mail compose or contact quick-create, along with its required parent permissions. Verify that each reviewed endpoint requiring a separate read permission denies access and discloses no record data. Then grant the endpoint's intended read permission and verify that the same request returns the expected record. Check list and detail permissions against their respective policies.

For direct contact CRUD, keep the action permission granted and vary the record owner. Compare search visibility with direct detail, edit, update and delete. For deletion, use contacts without linked leads so a business constraint cannot mask the ownership result. For mixed bulk requests, verify the branch's intended filtering or rejection and re-read the affected records.

## Delegated group assignment

For user creation and updates, compare every requested group against the groups the acting manager may delegate. Check the resulting user's effective visibility: an allowed role and view scope can still grant access to a different team's records through group membership. Verify the server enforces the same delegation policy for mixed group lists as for a single group.

Use two teams with distinct fixture records. Verify an allowed assignment and a denied outside-team assignment on both paths. A denied create must leave no usable account; a denied update must preserve prior memberships. Confirm the managed user's resulting visibility through a normal record view or list.

## Search and lookup response fields

Verify permission to use the endpoint, visibility of the result rows, and the allowed fields for each result separately. Trace request options through the shared criteria binding, repository query and final response serializer, including endpoints that return models directly. Check that callers can select, sort or include only the fields and relationships intended for that endpoint.

Use distinct harmless marker values on a visible base record and a related fixture. Exercise the supported search options and check both the response keys and their values against the expected records. An allowed key such as a title must still contain the title from the intended record. Verify that unsupported field or relationship options are rejected or leave the authorized response intact.

Verify that searches leave stored records unchanged. In an isolated test, capture the IDs, field values and row counts of harmless fixtures in the searched and related tables. Compare those snapshots immediately after a successful search and again after a request with an unsupported query option, whether the endpoint ignores it or returns an error. Read the fixtures back from storage for each comparison. A response status alone cannot establish that no rows changed or disappeared.

## Linked-record authorization

On create and update, trace each client-supplied relationship ID to the code that attaches or replaces the link, including repository calls and event listeners. Check the actor's permission to change the source record and to link the proposed target under its own access rules. For example, an activity editor may own the activity while the selected lead belongs to another group. For shared entities, use the documented sharing policy.

Use fixtures to verify that an allowed link succeeds, a denied create leaves no partial activity or link, and a denied update preserves the original relationship. Check the edit form and lookup response separately with an existing link whose target is now outside the actor's scope. Verify that neither exposes the target's name or other protected fields.

For nested inputs such as a lead's selected person or an activity's participant lists, authorize every target using the applicable entity's scope. Exercise an allowed list and a mixed list containing an out-of-scope fixture. Check both the persisted relationships and the immediate create or update response, including nested JSON resources. On rejection, verify that existing links remain intact, no partial links are stored, and the response contains no protected fixture values.

For timeline writes, separately check who may set the displayed author and which activity types are reserved for system events. Verify attribution against the authenticated actor or authorized system process when those fields are server-controlled.

For owned child rows such as lead products and quote items, verify membership in the specific parent being edited, even when both parents are visible to the actor. Resolve updates and deletes through that parent's relationship. Derive the parent key for a new line from the authorized parent. Check that submitted fields cannot override it.

Use two parents with distinct line items. Verify a valid edit to the first parent's line. If an edit supplies a line belonging to the second parent, verify that its price, quantity and parent key remain unchanged. Check that a rejected request also preserves the first parent's legitimate lines during cleanup of omitted items.

Test new, edited and removed lines independently for both leads and quotes. On a successful create, assert the new line belongs to the authorized parent even when the submitted fields include a different parent ID. On removal, assert exactly which line disappeared and verify the sibling lines on both parents.

## Import job ownership and denied writes

Follow the import access rules in `krayin-authorization`. With two users holding the same action permissions, exercise list, edit, replace, delete, validate, start, link, index, progress, source download and error-report download. Include own, other-owner and legacy ownerless fixtures. Use an individual user, a group user sharing the other owner's group and a global user. Assert the exact visible set, the permitted owner's file contents and the denial on each protected route.

Before a denied write, capture relevant rows, owner IDs, child relationships and file bytes. Reload them afterward and compare; a path can still exist after its contents have changed. For an endpoint that normally dispatches work, use the project's queue fake and assert the denied request enqueues no job.

## Queued and bulk operations

For imports, exports and Google Contacts jobs, identify the initiating user, the required action and every record the worker will read or change. Exercise dispatch with valid access, then deactivate the user, revoke the action or reassign a record before handling the job. Run each change independently with local fixtures and a fake external service. Verify current authorization at execution and retry, including what was written, exported or sent. Keep an authorized success case.

For a mixed-scope batch, establish whether the feature promises atomic rejection or permits partial success. Assert the documented outcome for permitted rows and verify excluded rows, files and relationships remain intact and absent from exported data.

## Import updates and deletes

For each update, upsert or delete, follow the importer's actual matching rule from the CSV row to the existing record. For example, a lead can match by ID and a person by email. Verify that the importing user is authorized for each matched record using its stored owner before applying any owner supplied in the row. Check this at write time, including when a queued or retried batch resumes after validation, using the initiating user's current scope.

Use an in-scope record as a positive control. For an out-of-scope record, check an update that keeps its owner, an update that requests reassignment, and a delete where supported. Verify that the record still exists with its original data and owner, and that the importing user's normal detail and list views still exclude it.

Check downloads of both the original import and its generated error report. With two individual-scope users holding the same import permission, verify that the owner receives the expected bytes for each artifact and the other user's response discloses neither file. Confirm the intended policy for older imports without an actor ID. Inspect download authorization independently of permission to start the import or access the storage disk.

## Upload storage and browser delivery

Trace each upload entry point, including activity attachments and file-type attributes, through validation, the selected disk and the response that serves the bytes. Identify which formats may be previewed inline. Check public storage links as well as authenticated download routes. When storage moved to a private disk, review how files from earlier versions are handled.

Use a permitted file as a positive control and harmless HTML or SVG as a delivery fixture. Confirm that each request reaches the intended handler. For a prohibited format, assert the file-specific validation error and absence of a stored file. For an accepted download-only format, verify that the stored bytes cannot be fetched directly from a public URL, that unauthorized reads are denied, and that an authorized response uses the intended Content-Type, attachment Content-Disposition and nosniff. Test any allowed inline preview separately.

For SVG-capable paths, verify that a sanitizer failure or empty result rejects the upload before publication. Use a harmless malformed fixture that reaches the sanitizer. Check for a file-specific failure, no published bytes and no usable public URL in the response. Where SVG is supported, a valid fixture should succeed and only the sanitizer's output should be served. Cover editor and attribute uploads independently, including a public form if it accepts that field.

Compare full-form and inline edits of the same File or Image attribute. Confirm that each entry point reaches the shared validation and storage controls. Use harmless non-image content with an image filename and verify a file-specific rejection for an Image attribute. For a File attribute, exercise an allowed attachment and verify private storage and the authorized download response.

For a custom File or Image attribute, trace the stored attribute value to its parent entity type and record. Check the parent entity's view permission and the specific record's data scope before serving bytes. Use a known, valid fixture path for both the download and any supported image preview. With the parent in scope but view permission missing, assert that no fixture bytes are disclosed. Grant view permission and repeat with an out-of-scope parent; the bytes must remain inaccessible. With both checks satisfied, verify that the response contains the expected fixture bytes.

## User-controlled values in translation placeholders

Trace record and form values used as translation replacements to their final renderer. In Blade, inspect whether the completed translation is escaped for its output context. For plain HTML text, use an escaped Blade echo around the translated result. Inside a Vue mount, also ensure the displayed text stays outside template evaluation. Review HTML email separately in its own rendering context.

Use distinct harmless markup markers in each replacement, such as a job title and an organization name. In the rendered element, assert that both complete values appear as literal text and that their markup creates no child elements. Exercise the fallback without the optional organization and verify that the job title still displays literally.

## Stored record text in Vue templates

Trace stored titles, names and descriptions into the actual mounted record view, including nested Blade components. Identify the Vue compilation boundary and check for a literal-text boundary such as an enclosing v-pre or a value passed as component data. In a browser, assert after mount that a harmless fixture containing literal template delimiters displays exactly as stored. Check each affected detail view separately; a list page, PDF or document title can render the same field by a different path.

## Stored values in Vue-bound attributes

Trace stored lookup labels, selected values and attribute codes from the Blade caller through any forwarded attributes to the final Vue prop. Inspect whether the browser passes a literal string or Vue evaluates the attribute as an expression. HTML entity decoding happens before Vue reads the attribute. Use ordinary attributes for literal strings and context-safe serialization for typed values that require a bound prop. Check the write rules for attribute codes before drawing conclusions about a dynamic prop name or value.

Exercise the real component with a harmless label such as `O'Brien & "Partners"`. After Vue mounts, assert that the prop contains the complete original string. For multiselect and checkbox writes, independently verify that the server accepts option IDs belonging to the relevant attribute and rejects IDs from another attribute.

## Stored text in an activity calendar tooltip

Trace the stored fields from `ActivityRepository::getActivities()` through `ActivityController::get()` and the event slot in `activities/index.blade.php`. Inspect the final DOM write in `Resources/assets/js/directives/tooltip.js` on both mount and update. JSON serialization and access to the record do not establish that its text is safe to interpret as HTML.

For a plain-text tooltip, compose the title, formatted times and optional description as text and use the directive's text mode. Keep existing stored records readable without a data migration. When reviewing another renderer of the same field, check the actual binding and any context-specific encoding independently.

Verify with an inert title or description such as `<b>Meeting</b> & review`. Assert that the real tooltip displays the literal characters, contains no element from the fixture, and updates correctly when the description is absent.

## Spreadsheet formula injection in DataGrid exports

Trace user-controlled values through the DataGrid's export mapping and the writer for each supported format. Check the final text after formatting, including custom attributes and combined fields. Use harmless fixtures such as the text `=1+1`, ordinary text, and a genuine negative numeric value. Include text beginning with spreadsheet formula prefixes or leading control characters.

Export through the normal DataGrid entry point and inspect the resulting CSV, XLS and XLSX files. For CSV, parse the field and verify that the chosen neutralization survives parsing; CSV quoting alone only delimits the field. For XLS and XLSX, inspect the cell type without evaluating it and verify that formula-like text is stored as text. Check that ordinary text round-trips and that legitimate negative numbers retain their numeric meaning.

Include a public entry point when the report identifies one. For a configured web form, submit harmless formula-like text and a valid phone number with a leading plus sign through exposed fields. Confirm the CRM preserves the values, then inspect the resulting person or lead export for safe text handling after formatting.

## Dashboard statistics and PDF exports

For each dashboard metric, identify which records contribute before counting, summing, averaging, grouping or ranking. For joined reports, include the ownership policy on contributing rows. Compare the stats response and the corresponding PDF output for the same user and filters.

Use distinct values for own, same-group and outside-group fixtures in the same date range, pipeline and stage. Assert exact expected counts, revenue, quantities and ranking where applicable under individual, group and global scope. Change an excluded record while keeping the report filters constant. Choose a change that affects the metric, such as adding a qualifying record for a count or changing revenue for a sum. The restricted result should stay stable and the corresponding global metric should change.

## Leads pilot

Start at `packages/Webkul/Admin/src/Routes/Admin/leads-routes.php`, `packages/Webkul/Admin/src/Http/Controllers/Lead/LeadController.php` and `packages/Webkul/Admin/src/DataGrids/Lead/LeadDataGrid.php`. Follow the routes actually registered for the branch.

Use leads owned by the actor, a colleague in the same group, and a user in a different group. With the read action granted, compare the expected sets below across list, detail and applicable export or count paths. Keep pipeline, stage and filters constant.

| View scope | Own | Same group | Other group |
| --- | --- | --- | --- |
| Individual | Visible | Hidden | Hidden |
| Group (actor and colleague share a group) | Visible | Visible | Hidden |
| Global | Visible | Visible | Visible |

Repeat the relevant check with the action permission removed, including for an otherwise visible lead. For write reviews, verify the permitted change and assert that excluded records retain their original values. For reads, check response fields, exported rows or aggregate values as appropriate.

## Mail body rendering in the inbox

Trace inbound messages, composed replies and edited drafts through the server-side filter and the mail-specific browser renderer. Check the stored body and the rendered DOM separately. Include a previously stored message so the render-time check also covers mail saved before the current write-time filter.

Use harmless local fixtures with ordinary paragraphs, lists and emphasis alongside inert form controls and positioned content. In both the inbox preview and the full thread, verify that interactive controls are absent, message content cannot cover the surrounding CRM controls, and ordinary formatting stays readable. Inspect the actual rendered result after the view updates.

Check how the message enters the CRM. For an inbound webhook, verify the configured receiver authentication before processing an event. Treat the external sender and the authenticated delivery service as distinct actors when assessing who controls the message content.

## Inbound email threading

Review each supported receiver, including SendGrid and IMAP. Follow In-Reply-To, References and reply-address matching separately. Check that each path matches a complete message identifier and that newly generated reply identifiers are unpredictable. Identify the policy for accepting a sender into the matched conversation and verify how the receiver enforces it.

Use local message fixtures to verify that a legitimate reply joins the intended thread. For unrelated senders and unmatched or partial references, check the expected policy outcome and inspect the stored thread afterward. An unrelated message must leave the original thread's children, reference IDs and folder membership unchanged, including when the thread is in trash.

## OAuth account linking

Trace the connection from the authorization redirect through the callback to the stored CRM account link. Verify that a fresh, single-use state value binds each attempt to the initiating session and CRM user, and that the callback validates it before exchanging a code or changing a link.

Use a fake provider and an existing linked account. Verify that a valid callback links the intended provider account to the initiating user. For missing, mismatched, cross-session and replayed state, assert that the callback makes no token exchange and leaves the existing account link and credentials unchanged.

## Trusted origin for password-reset links

Trace the reset notification to the final email link. Verify that the scheme, host and port come from the trusted application URL configuration and that the path points to the intended reset route. Include any configured application base path.

Render the real notification with a dummy token and distinct configured and request origins. Isolate any test-suite URL overrides that could mask the application's behavior. Parse the action link from the rendered email and assert its exact expected destination, including the dummy token. Use an in-memory mail transport if exercising dispatch. Record whether verification covered rendering or the full reset request.

## Installer lifecycle

Review the installer controls for both browser and API routes. Verify that a genuine fresh or in-progress installation can complete its intended steps. Once setup is complete, check that the server refuses further setup writes regardless of request format. Include completed legacy installations and a missing marker file when the branch supports those states. In isolated regression tests, verify the denial and assert that administrator credentials, roles and installation configuration remain unchanged.

## Supported branches and released fixes

For a bundled backport report, give each claimed control its own evidence and status, including installer access, upload rules, outbound webhook destination validation, public-form field permissions or query filters as applicable. For version or backport claims, read the project's `SECURITY.md` to identify supported release lines. Track each distinct claim separately. For each applicable line, inspect its branch head and latest published release tag, recording the exact revisions examined. Compare the effective safeguard and regression coverage across revisions; an equivalent backport can have a different commit hash.

Record the status for each claim and release line: released fix, branch-only fix, gap present, or unverified. A local tag search only establishes which refs exist locally. If a revision is unavailable or a test was only inspected, say so. Distinguish local working-tree changes and advisory attribution from fixes verified in a published release.

## Report

Close each finding against the exact affected route or worker, operation and output. Cite the current file and line, test name, command run, result and what the assertion proves. For stored text, use the final-output checks above for both initial and updated DOM or the serialized export file, as applicable. A passing unknown-line-ID test covers an existing-line update; keep the new-line parent assignment case open until its own assertion passes. Label source-only findings and skipped or blocked cases explicitly.

When assessing an existing report, distinguish reporter evidence, reviewed source, executed regression results and unresolved claims. If a fix is requested, run the focused checks on the changed path and record the outcome or blocker. For each supported finding, give the affected role and action, expected rule, actual behavior, source file and line, data or state affected, impact, and a focused fix with a regression assertion. Explain severity using the access required and the scope of the effect. Distinguish source inspection from tests actually executed. End with reviewed paths, unresolved policy questions and coverage gaps. When the reviewed paths satisfy the rule, say which controls enforce it.
