# December - ish
* Update config settings.
* If we don't have the prod AE endpoints yet, we can use UAT as we just use it for validation
* Set UseCoA to true
* Update to AE prod settings when available
* In sloth, only approve txns that have KFS accounts


# January
* Approve AE Txns (at this point, the different harvest teams in sloth can approve on any time schedule)


# Default Config settings:

    "AggieEnterprise": {
    "GraphQlUrl": "[External]",
    "Token": "[External]",
    "ConsumerKey": "[External]",
    "ConsumerSecret": "[External]",
    "TokenEndpoint": "[External]",
    "ScopeApp": "HRV-Web",
    "ScopeEnv": "Test",
    "UseCoA": "false",
    "NormalCoaNaturalAccount": "770006",
    "PassthroughCoaNaturalAccount": "770002"
    }

