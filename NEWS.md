## 1.2.6 2026-12-16
* Enrich loans through the consortium batch item search instead of the `expandAll=true` instance search. (MCBFF-236)

## 1.2.5 2026-11-17
* Update `folio-spring-support` to 10.0.1 (MCBFF-219)

## 1.2.4 2026-11-16
* Upgrade to SpringBoot v4.1.1 (MCBFF-219)
* Pick slips printed in Central tenant does not contain values for some tokens (MCBFF-225)

## 1.2.3 2026-10-21
* Send limit when querying mediated requests and batch details (MCBFF-224)

## 1.2.2 2026-08-14
* Adding Missing Dependencies (MCBFF-197)
* Populate staff slip material type and loan type with names instead of IDs (MCBFF-195)
* Send `limit` when querying mediated requests and batch request details, so batch info is not dropped for patrons with more than 10 batched requests (MCBFF-216)

## 1.2.1 2026-06-25
* Resolve instance for batch details endpoint (MCBFF-186)

## 1.2.0 2026-04-15

* Remove sensitive data from logs (MCBFF-65)
* Close secure-tenants loans after claimed-returned items check in (MCBFF-158)
* Upgrade to Spring Boot 4.0 and Spring 7.0 (MCBFF-157)
* Enable GitHub Workflows (MCBFF-172)
* Fix custom tenant service enable/disable handling
* Update batch-request DTOs and secure-tenant detail endpoints (MCBFF-173)
* Update module descriptor and add enriched circulation-request endpoint (MCBFF-163)
* Forward check-in requests to mod-requests-mediated (MCBFF-165)
* Deliver mediated multi-item batch endpoints and schema fixes (MCBFF-139)
* Fix module compilation on Windows (MCBFF-146)
* Remove barcode quotes and add fetch-by-query endpoint (MCBFF-136)
* Update requests-mediated-loans interface and mark missing API (MCBFF-133)
* Search instances with `expandAll=true` (MCBFF-134)
* Implement claim-item-returned API (MCBFF-115)
* Search instances by itemId in batches (MCBFF-122)
* Bump dev dependencies
* Update `item-storage` interface version (MCBFF-116)
* Set up Dependabot (MCBFF-103)
* Update for split Search & Browse APIs (MCBFF-118)
* Implement declare-item-lost API (MCBFF-114)
* Refactor schemas and OpenAPI files (MCBFF-18)
* Fix local builds (MCBFF-106)
* Enrich items for secure tenants (MCBFF-104)
* Handle duplicate item IDs in search responses (MCBFF-107)
* Add missing tokens to due-date slip (MCBFF-102)
* Forward secure-tenant check-outs to mod-requests-mediated (MCBFF-95)
* Close secure-tenant loans on central check-in (MCBFF-90)
* Support returns workflow for central check-in with holds (MCBFF-88)
* Add discoveryDisplayName to allowed service points (MCBFF-93)
* Add location and loan-type fields to requests/search-instances (MCBFF-87)
* Populate call number from holdings when item value is empty (MCBFF-75)

## 1.1.0 2025-03-13

* Proxy check out based on condition (MCBFF-69)
* Add mod-settings permissions to the system user (MCBFF-77)
* Update to Java 21 (MCBFF-81)
* Check-out API (MCBFF-68)
* Check in all items from Central tenant (MCBFF-66)
* Rebuild check-in response - item, loan (MCBFF-67)
* Create external mediated requests (MCBFF-46)
* Fetch item details for external request (MCBFF-44)
* Populate staff slip context for non-DCB items (MCBFF-51)
* Update hardcoded effective location during check-in (MCBFF-38)
* Change allowed service point logic (MCBFF-52)
* Fix Allowed SP for non-ECS requests (MCBFF-36)
* Add missing required interfaces (MCBFF-40)
* Check-in API (MCBFF-37)
* Endpoint `create-ecs-request-external` returns primary request (MCBFF-32)
* Failsafe approach to ECS requesting (MCBFF-21)
* Add editions to instance search results (MCBFF-17)
* Fix staff slip token name (MCBFF-27)
* Pass patron group to allowed SP call for non-central ECS case (MCBFF-25)
* Add `tlr-settings` interface dependency (MCBFF-26)
* Add system user to module descriptor (MCBFF-24)
* Make mod-tlr dependency optional, fix allowed SP routing (MCBFF-20)
* Make `pickupServicePointId` field non-required for POST `/circulation-bff/requests` endpoint (MCBFF-19)
* Add new endpoints to proxy to old or new slip endpoints (MCBFF-12)
* Add excludes config `api-doc`
* Increase minor version, fix typo requestLevel (MCBFF-6)
* Add endpoint to resolve external user IDs (MCBFF-7)
* Update folio-spring-support to 8.2 (MCBFF-15)

## 1.0.0 2024-11-01

* Add `hrid` parameter to request schema (MCBFF-13)
* Search Instances API (MCBFF-4)
* Create endpoint for mediated request Save & Confirm (MCBFF-10)
* Proxy instance search calls to mod-search (MCBFF-3)
* Enable BFF for allowed service points functionality (MCBFF-5)
* Create a skeleton endpoint for mod-search facade (MCBFF-2)
* Implement `tenant` API (MCBFF-8)
* Enable GitHub Workflows `api-lint`, `api-schema-lint`, and `api-doc` (FOLIO-3678)
* Add initial files (MCBFF-1)
