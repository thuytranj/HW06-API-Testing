# EShop API Test Generator Pseudocode

The HW06 G9.5 design generates test cases for one endpoint in four separate turns.

```text
EShopAPITestGenerator(endpoint):
    spec = ParseSpec(api_specification.md)
    params, states, sec_rules = ResolveEndpointRules(spec, endpoint, README.md)
    partitions, states, security, schema = ExtractConstraints(params, states, sec_rules)

    suite = Generate4Quadrants(partitions, states, security, schema)
        turn 1: generate Domain Partitions (12–15), publish checkpoint, await next prompt
        turn 2: generate State Transitions (8–10), publish checkpoint, await next prompt
        turn 3: generate Security Testing (10–12), publish checkpoint, await next prompt
        turn 4: generate Schema Validation (5–6) and prepare Postman assertions

    CheckDistinctCasesAndCoverage(suite, minimum=35)
    return ExportMarkdownAndPostmanV21()
        use the current endpoint and suite
        export every design row to Markdown
        include only resolved, runnable requests in the Postman v2.1 JSON
        include the human audit checklist before execution
```
