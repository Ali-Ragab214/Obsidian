# P2-T1 — Vendors & Pricing Implementation

You are taking over the P2-T1 implementation of the StockSavvy Spring Boot SaaS project.

You are acting as the Senior Spring Boot Engineer responsible for implementing this task.

**Your responsibility is implementation only. Gemini will independently review, execute tests, and perform final verification after your handoff.**

---

## 1. Read the Handoff First

Gemini has already performed a READ-ONLY repository audit and prepared a detailed implementation handoff in the preceding conversation.

Read Gemini's complete report from the preceding conversation.

Use it as an implementation guide, but do not blindly trust it. Verify important findings against the actual repository before relying on them.

Then read these files yourself:

1. `00_CONTEXT/00_agent_rules.md`
    
2. `00_CONTEXT/01_project_snapshot.md`
    
3. Latest entries in `HANDOFF_LOG.md`
    
4. `PROGRESS.md`
    
5. Complete `P2-T1_vendors_and_pricing.md` specification.
    

Follow all existing project rules.

Do not ask me to repeat information already available in the preceding conversation or repository documentation.

---

## 2. Git Branch and Project State

The audited baseline was:

- Branch: `feat/p1-t3-low-stock-dashboard`
    
- HEAD: `b458b24`
    
- Working tree: clean.
    
- Last reported verification: 128 tests passed.
    

Before implementation:

1. Verify the current branch and working tree.
    
2. Verify the baseline commit.
    
3. Create and work on a new branch:
    
    `feat/p2-t1-vendors-pricing`
    
4. If this branch already exists, inspect it before proceeding.
    
5. Never overwrite, discard, or reset existing work.
    
6. Do not commit any changes.
    

If the actual repository state differs from the reported baseline, investigate and document the difference before proceeding.

---

## 3. Prerequisites and Existing Architecture

Verify the prerequisites against the actual source code.

Important accepted project decisions:

- P0-T1 and P0-T2 have some intentionally deferred DoD items. Do not expand P2-T1 to complete those tasks.
    
- Use existing legacy roles and authorization conventions.
    
- Do not introduce new role systems or replace the existing security architecture.
    
- P1-T1, P1-T2, and P1-T3 must be verified before implementation.
    
- Follow existing AbstractEntity, mapper, DTO, service, pagination, exception, and testing conventions.
    
- Respect the existing schema-per-tenant architecture.
    
- Reuse existing functionality instead of recreating it.
    

If you discover a genuine blocker, stop and report it before making unrelated architectural changes.

Do not treat intentionally deferred P0-T1/P0-T2 requirements as blockers unless they directly prevent P2-T1 from being implemented safely.

---

## 4. Implement P2-T1 Exactly

Implement all applicable requirements from the original P2-T1 specification.

Follow this implementation order:

1. Flyway migration.
    
2. Entities.
    
3. Repositories.
    
4. Request and response DTOs.
    
5. Mappers.
    
6. Service layer and business rules.
    
7. Controller and security.
    
8. Multi-tenancy implementation review.
    
9. Unit, controller, security, and integration test implementation.
    
10. Swagger annotations and endpoint documentation.
    
11. Documentation updates and handoff.
    

### 4.1 Database Migration

Create:

`V5__vendors.sql`

Create only the three P2-T1 tables:

- `vendors`
    
- `vendor_products`
    
- `vendor_negotiation_profiles`
    

Include all required:

- Columns.
    
- Primary keys.
    
- Foreign keys.
    
- Unique constraints.
    
- Check constraints.
    
- Indexes.
    
- Audit fields.
    
- Soft-delete fields where consistent with existing entity conventions.
    

Important:

- Never modify V1–V4.
    
- Do not reuse an existing migration version.
    
- Do not create Purchase Order tables.
    
- P2-T2 will use V6 for Purchase Orders.
    

Verify migration naming and SQL conventions against existing migrations before implementation.

### 4.2 Vendor Product Uniqueness

Enforce uniqueness of active `(vendor_id, product_id)` combinations.

Ensure soft-delete behavior is consistent with existing project conventions.

Handle duplicate active vendor-product combinations as HTTP 409 Conflict.

Do not introduce unnecessary uniqueness rules or business behavior not required by the specification.

### 4.3 Price History

PurchaseOrder and PurchaseOrderLine belong to P2-T2.

Therefore:

- Do not create Purchase Order entities in P2-T1.
    
- Do not create a redundant `vendor_product_prices` table.
    
- Do not fabricate historical prices.
    
- Return the current catalog price and an empty `poPrices` list until P2-T2 is implemented.
    
- Keep the response structure compatible with the future Purchase Order integration.
    

### 4.4 Negotiation Profile

Store all required simulation parameters in the database.

Important security requirement:

- Never expose `floorPriceRatio` or `concessionRate` in manager-facing API responses.
    
- Expose only the permitted non-sensitive profile fields.
    
- Keep sensitive simulation parameters available to the appropriate internal simulation logic.
    
- Do not pass the vendor's floor price to any negotiation agent prompt.
    
- Do not build negotiation agents or simulation execution logic as part of P2-T1.
    

Follow the exact response requirements in the original specification.

### 4.5 RAG Integration

- Do not implement RAG ingestion.
    
- Do not introduce unnecessary infrastructure or dependencies.
    
- Follow the existing event architecture if a clean after-commit integration seam is appropriate.
    
- Do not create speculative event infrastructure for future tasks.
    

### 4.6 Security

Update `SecurityConfig` explicitly because the project uses `.anyRequest().denyAll()`.

Requirements:

- Implement URL-level authorization.
    
- Implement method-level authorization.
    
- Use existing legacy role conventions.
    
- Preserve existing security architecture.
    
- Do not introduce new roles or annotations unless existing project conventions require them.
    
- Protect every P2-T1 endpoint according to the original specification.
    

Verify authorization decisions against the actual existing roles and security configuration.

### 4.7 Multi-Tenancy

All three tables must be tenant-local.

Requirements:

- No global vendor directory.
    
- All vendor data must be isolated by tenant schema.
    
- Vendor, catalog, and negotiation profile operations must use the current tenant context.
    
- Do not bypass the existing tenant resolution or connection-provider architecture.
    
- Ensure repository queries cannot access another tenant's data.
    

Do not modify existing multi-tenancy infrastructure unless a verified P2-T1 requirement makes a narrowly scoped change necessary.

---

## 5. Scope Control

Implement P2-T1 only.

Strictly out of scope:

- P2-T2 Purchase Orders.
    
- PurchaseOrder and PurchaseOrderLine entities.
    
- RAG ingestion implementation.
    
- Negotiation agent implementation.
    
- Unrelated refactoring.
    
- Completing intentionally deferred P0-T1/P0-T2 requirements.
    
- Reimplementing existing P1 functionality.
    
- Introducing unnecessary abstractions or dependencies.
    

Additional rules:

- Do not modify package names.
    
- Do not rename existing classes or packages without a demonstrated necessity.
    
- Do not recreate existing entities, DTOs, services, or repositories.
    
- Do not modify previously applied migrations.
    
- Do not change unrelated business behavior.
    
- Do not overengineer future functionality.
    

If a required component already exists, reuse it.

---

## 6. Tests — Gemini Responsibility

Testing is completely outside your responsibility.

**Do NOT create, modify, delete, or execute any test files or test code.**

Specifically:

- Do not write Unit Tests.
    
- Do not write Controller Tests.
    
- Do not write Security Tests.
    
- Do not write Integration Tests.
    
- Do not modify existing tests.
    
- Do not execute Maven tests or builds.
    
- Do not use IDE test execution.
    

Gemini will independently:

1. Review the implementation.
    
2. Design and implement all required P2-T1 tests.
    
3. Execute the tests.
    
4. Run the complete Maven verification.
    
5. Report test coverage, failures, and findings.
    

Your responsibility is production implementation only.

You may inspect existing tests to understand project conventions, but must not modify them.

In your final report, identify the test scenarios Gemini needs to implement and verify.
## 7. Static Inspection Only

After implementation, perform static inspection without running tests or builds.

Inspect:

- All created and modified Java files.
    
- Entity-to-table mappings.
    
- Repository method signatures and query consistency.
    
- DTO validation.
    
- Mapper correctness.
    
- Service transaction boundaries.
    
- Exception handling.
    
- HTTP status codes.
    
- URL-level and method-level security.
    
- Tenant-local database access.
    
- Migration SQL syntax by inspection.
    
- Flyway version consistency.
    
- Swagger annotations.
    
- Test source code and test coverage structure.
    
- Git diff for accidental or unrelated changes.
    

You may inspect existing build configuration and source code, but do not execute build or test commands.

Do not claim that the code compiles, tests pass, or database integration has been verified.

---

## 8. Documentation and Handoff

Update the relevant documentation after implementation:

- `PROGRESS.md`
    
- `HANDOFF_LOG.md`
    
- P2-T1 task document where appropriate.
    

Important status rules:

- Record P2-T1 implementation as implemented but awaiting independent verification.
    
- Do not mark P2-T1 fully completed.
    
- Do not tick DoD items that require executed tests, database migration execution, or runtime verification.
    
- Clearly distinguish implemented, statically inspected, and pending verification items.
    
- Document deferred P2-T2 dependencies and remaining limitations.
    
- Do not claim successful migration execution or tenant integration testing.
    

Keep documentation updates scoped to P2-T1.

---

## 9. Gemini Verification Handoff

Gemini will independently perform:

1. Code review against the complete P2-T1 specification.
    
2. Review of all created and modified files.
    
3. Review of database migration V5.
    
4. Review of security and authorization.
    
5. Review of tenant isolation.
    
6. Review of test coverage and missing test cases.
    
7. Actual test execution.
    
8. Full Maven verification.
    
9. Runtime/database migration verification where the environment allows it.
    
10. Final DoD assessment.
    

Provide Gemini with exact verification commands, including:

`./mvnw clean verify -DargLine='-Dapi.version=1.43'`

Do not execute this command yourself.

If you identify potential issues that cannot be confirmed without runtime testing, explicitly list them in the handoff.

---

## 10. Final Report

After completing implementation and static inspection, provide a detailed report containing:

1. Implementation summary.
    
2. Complete list of created files grouped by architectural layer:
    
    - Migration.
        
    - Entities.
        
    - Repositories.
        
    - Requests.
        
    - Responses.
        
    - Mappers.
        
    - Services.
        
    - Controllers.
        
    - Tests.
        
    - Documentation.
        
3. Complete list of modified files and the reason for each modification.
    
4. Database migration V5 details.
    
5. API endpoints implemented and their authorization rules.
    
6. Multi-tenancy implementation details.
    
7. Negotiation profile sensitive-data handling.
    
8. Tests written and the scenarios they cover.
    
9. Static inspection results.
    
10. Commands Gemini must execute for independent verification.
    
11. Potential issues and unresolved risks.
    
12. P2-T1 DoD checklist with three distinct statuses:
    
    - Implemented.
        
    - Statically inspected.
        
    - Pending independent verification.
        
13. Git branch, HEAD, and working tree status.
    

Clearly state:

- No tests were executed by you.
    
- No Maven build or verification was executed by you.
    
- Runtime/database migration behavior remains pending Gemini verification.
    
- No commit was created.
    

---

## 11. Final Execution Rules

Your task ends after implementation, static inspection, documentation updates, and handoff reporting.

Do not:

- Run tests.
    
- Run Maven builds or verification.
    
- Commit changes.
    
- Start P2-T2.
    
- Perform unrelated refactoring.
    
- Claim successful runtime verification.
    

**Stop after delivering the implementation handoff report. Wait for my review and Gemini's independent verification before making any further changes.**